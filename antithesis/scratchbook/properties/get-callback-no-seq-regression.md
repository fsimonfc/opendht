# get-callback-no-seq-regression — Single `get` Operation Never Emits Stale Sequence After Newer Sequence

- **Priority:** Medium
- **Type:** Safety
- **Primary Assertion:** `Always` (`"single_get_no_stale_seq_after_newer_seq"`)
- **Surfaced by Focuses:** Focus 4 (Protocol Contracts), Focus 7 (Distributed Coordination), Focus 9 (Idempotency and Replay)

## Evidence Trail & Relevant Code Paths

Unlike `Dht::listen` (which wraps deliveries in `OpValueCache` to filter stale `seq` versions across multiple replicas), `Dht::get` (`src/dht.cpp:1165-1240`) uses a flat `GetStatus` struct with `std::map<Value::Id, Sp<Value>> values`!

Look directly at the `get` deduplication callback in `src/dht.cpp:1182-1200`:
```cpp
[=](const std::vector<Sp<Value>>& values) {
    if (status->done)
        return false;
    std::vector<Sp<Value>> new_values {};
    for (const auto& v : values) {
        auto it = status->values.find(v->id);
        if (it == status->values.end() || !(*it->second == *v)) {
            if (!filter || filter(*v)) {
                new_values.push_back(v);
                status->values[v->id] = v;
            }
        }
    }
    if (!new_values.empty() && !getcb(new_values)) { ... }
    return true;
}
```

Two distinct anomalies occur in lines `1187-1192`:
1. **No `seq` monotonicity check (`!(*it->second == *v)`)**:
   `status->values` only checks equality (`Value::operator==`, `src/value.cpp` / `include/opendht/value.h:464-478`), **not** `v->seq > it->second->seq`!
   - Suppose Replica 1 answers first with `(id=7, seq=2, "new")`: `status->values[7]` becomes `"new"` (`seq=2`) and `getcb` receives `seq=2`.
   - Next, lagging Replica 2 answers with `(id=7, seq=1, "old")`: `*it->second == *v` is **false**, so `Dht::get` overwrites `status->values[7] = "old"` (`seq=1`) and emits stale `seq=1` to `getcb`!
   - Worse still: Replica 3 then answers with `(id=7, seq=2, "new")` again! Because `status->values[7]` was overwritten with `"old"`, `*it->second == *v` is **false again**, so `Dht::get` emits `seq=2` a **second time** (ping-ponging `seq=2 -> seq=1 -> seq=2` within a single `get` call)!
2. **Cached `SearchCache::get` vs. live `Search::get` divergence (`src/op_cache.h:220-240`)**:
   If `SearchCache` already has a cached `OpCache` listener for that query, `SearchCache::get` serves from `OpValueCache` (which *does* suppress stale `seq`), whereas an uncached `get` runs `Search::get` and exhibits the ping-pong regression!

## Failure Scenario

1. Node `W` edits `(h, id=7)` from `(seq=1, "v1")` to `(seq=2, "v2")` while Antithesis delays `AnnounceValue("v2")` to half of the 8 replicas for `h`.
2. Reader `R` (with cold `SearchCache` for `h`) calls `R.get(h).get()` (which accumulates all `getcb` values into a `std::vector<Sp<Value>>`, `include/opendht/dhtrunner.h:167-182`).
3. Replies interleave from updated and lagging replicas: `R.get(h).get()` returns `[v2(seq=2), v1(seq=1), v2(seq=2)]` — both regressing in `seq` and returning duplicate copies of `v2`!

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** in both production code and `tests/` (`tests/test_opcache.cpp` tests `OpValueCache`, which `Dht::get` does not use on cold queries!).
- **Workload-side instrumentation**:
  In every `DhtRunner::get` `GetCallback`, record `max_seq_per_vid[v->id]` for the duration of that `get` operation and assert `Always(seen.find(v->id) == seen.end() || v->seq > seen[v->id], "single_get_no_stale_seq_after_newer_seq")`. (Note: for same-`seq` conflicting unsigned puts, restrict check to signed/editable values where `(h, vid)` edits are strictly ordered by `seq`.)

## Key Observations

- Notice the direct impact on `SecureDht::putSigned` (`src/securedht.cpp:374-394`): `putSigned` uses `get` and tracks the highest `seq` manually (`if (!found || v.seq > found->seq) found = v`), implicitly working around `Dht::get` returning stale versions out of order, whereas `DhtRunner::get` future callers (`node.get(h).get().back()`) assuming the last emitted version for `vid` is newest will read stale data!

## Open Questions

- None

### Investigation Log

#### Does `DhtRunner::get` use `OpValueCache` or raw `GetStatus::values`?

- **Examined:** `src/dht.cpp:1165-1240` (`Dht::get`), `src/dht.cpp:585-616` (`Dht::searchSendGetValues`, `Search::get`), `src/op_cache.h:220-240` (`SearchCache::get`), `include/opendht/dhtrunner.h:167-182`.
- **Found:** `Dht::get` (`src/dht.cpp:1182`) creates `GetStatus` on the heap (`std::map<Value::Id, Sp<Value>> values`) and passes its lambda into `search(id, AF_INET, cb, ...)` and `search(id, AF_INET6, cb, ...)`, plus reads local `storageGet` first. Even when `SearchCache::get` hits a warm `OpCache` on one family, `GetStatus` merges `{local, AF_INET, AF_INET6}` using `!(*it->second == *v)` without comparing `seq`!
- **Conclusion:** Confirmed primary-source bug across both cold `Search::get` and cross-family `{local, IPv4, IPv6}` merging in `Dht::get`.
