# signed-edit-monotonicity — Signed Value Edits Never Regress in Sequence Number

- **Priority:** High
- **Type:** Safety
- **Primary Assertion:** `Always` (`"signed_value_seq_strictly_monotonic_and_owner_immutable"`)
- **Surfaced by Focuses:** Focus 1 (Data Integrity), Focus 6 (Security Boundaries), Focus 9 (Idempotency and Replay)

## Evidence Trail & Relevant Code Paths

Editable values in OpenDHT rely on cryptographic ownership and sequence numbers (`uint16_t Value::seq`):
1. **Storage-side edit enforcement (`src/securedht.cpp:179-243`, `include/opendht/default_types.h`)**:
   `SecureDht::getType` wraps every `ValueType`'s `editPolicy` (`src/securedht.cpp:211-241`):
   - If the existing value `o` is signed (`o->isSigned()`), an incoming replacement `n` is rejected unless `n->owner && o->owner->getId() == n->owner->getId()`, `n->isSigned()`, `n->seq > o->seq`, and `n->checkSignature()` succeeds!
2. **Cache-side sequence filtering (`src/value_cache.h:183-209`, `src/op_cache.cpp:15-31`)**:
   - `ValueCache::addValue` (`src/value_cache.h:187-196`) only updates an existing entry if `data->seq > v->second.data->seq`!
   - `OpValueCache::onValuesAdded` (`src/op_cache.cpp:20-31`) updates `stored.data = v` when `diff > 0` (`(int)v->seq - (int)stored.data->seq > 0`), increments `refCount` if `diff == 0 && *stored.data == *v`, and ignores `diff < 0`.
3. **Subtle Hazards Under Faults & Concurrency**:
   - **`uint16_t` sequence number space & split-brain `SecureDht::putSigned` (`src/securedht.cpp:348-395`)**: `putSigned` performs an asynchronous network `get(hash, ..., Where().id(val->id))` (`lines 374-394`) before choosing `val->seq = max_seq + 1`. If two `putSigned` calls for the same `(hash, id)` are issued concurrently on the same node, or sequentially across a network partition where the pre-`get` misses `seq = k`, both sign different payloads with the **same `seq = k`**. Half the replicas accept payload `A` (`seq = k`) and reject `B` (`n->seq > o->seq` is false for equal `seq`), while the other half accept `B` and reject `A` — permanent non-converging split-brain at equal `seq`!
   - **`OpValueCache` signed vs. unsigned `int` diff (`src/op_cache.cpp:19`)**: Computes `int diff = v->seq - stored.data->seq;` (non-wrapping `int`, matching `SecureDht::editPolicy`'s `n->seq > o->seq`, with no wraparound past `65535`).

## Failure Scenario

1. Owner `O` publishes signed value `(h, id=1, seq=1, "v1")`, followed by `(h, id=1, seq=2, "v2")` and `(h, id=1, seq=3, "v3")`.
2. Antithesis delays and duplicates UDP `AnnounceValue` and `UpdateValue` packets so `"v1"` and `"v2"` arrive at storage nodes and listeners *after* `"v3"` has already been stored and delivered, while concurrent `putSigned` calls race during partitions.
3. Any defect in `Storage::store`, `ValueCache`, `OpValueCache`, or proxy JSON re-serialization (`Value::Value(const Json::Value&)` in `DhtProxyClient`) that accepts a lower `seq` or changes `owner` violates monotonicity.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** as an Antithesis assertion. `tests/test_opcache.cpp` (`testStaleAddIgnored`) and `tests/test_crypto.cpp` check isolated sequential cases without packet reordering, proxy serialization, or concurrent `putSigned` races.
- **Workload-side & SUT-side instrumentation**:
  - In every `listen` callback (`OpValueCache` output) and on every node's local `Storage` inspection for signed values, track `last_seen_seq[(observer, h, vid)]` and `initial_owner[(h, vid)]` and assert `Always(v->seq > prev_seq && v->owner->getId() == initial_owner && v->checkSignature(), "signed_value_seq_strictly_monotonic_and_owner_immutable")` whenever an `expired=false` update is emitted for `(h, vid)`.

## Key Observations

- Keep workload `putSigned` Calls for a single `(h, vid)` serialized on the writer when testing replica convergence (or explicitly test concurrent `putSigned` in a separate conflict check), because two concurrent `putSigned` calls both reading `max_seq` before either `put` lands will deterministically produce conflicting payloads with identical `seq` (`src/securedht.cpp:374-394`).

## Open Questions

- None

### Investigation Log

#### Does `DhtProxyServer` / `DhtProxyClient` JSON serialization preserve `seq`, `owner`, and `signature` for signed values?

- **Examined:** `src/value.cpp:211-241` (`Value::toJson`), `src/dht_proxy_server.cpp:740-870`, `src/dht_proxy_client.cpp:360-470`.
- **Found:** `Value::toJson` (`src/value.cpp:219-227`) packs `seq`, `owner->toString()`, `recipient`, and base64 `signature` into JSON so `SecureDht` over `DhtProxyClient` runs `getCallbackFilter` signature and sequence checks locally.
- **Conclusion:** Resolved; proxy-mode listeners can enforce the exact same `Always` invariant.
