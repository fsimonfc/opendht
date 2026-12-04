# listener-no-premature-expire-with-live-replicas — Active Listener Never Emits False Expiration While Synced Replicas Hold Value

- **Priority:** High
- **Type:** Safety
- **Primary Assertion:** `Always` (`"listener_no_premature_expire_while_replicas_live"`)
- **Surfaced by Focuses:** Focus 1 (Data Integrity), Focus 7 (Distributed Coordination), Focus 9 (Idempotency and Replay)

## Evidence Trail & Relevant Code Paths

`Dht::listen` deduplicates updates across local storage and up to `LISTEN_NODES` (`4`) remote peers per address family via `OpValueCache` (`src/dht.cpp:1049`, `src/op_cache.h/.cpp`). Three independent mechanisms in the codebase can cause a listener to receive a false `expired = true` callback (or inverted `expired -> added` sequence) while live replicas still hold the value:

1. **Edit `refCount = 1` clobber under partial edit propagation (`src/op_cache.cpp:20-26`, `38-55`)**:
   ```cpp
   int diff = v->seq - stored.data->seq;
   if (diff > 0) {
       stored.data = v;
       stored.refCount = 1;
       stored.updated = t;
       emplace = true;
   }
   ```
   Suppose peers `N1, N2, N3, N4` all hold `v(id=1, seq=1)` (`stored.refCount == 4`). An owner edits `id=1` to `v(id=1, seq=2)`, and packet loss delivers `seq=2` **only to `N1`** (`N2..N4` still hold live `seq=1`). `N1` pushes `UpdateValue(v(seq=2))`, resetting `stored.refCount = 1`. Next, `N1` crashes, becomes unreachable (`ValueCache` unsyncs/expires after `30s`), or evicts `id=1` under quota pressure: `N1`'s `ValueCache` emits `onValuesExpired({v(seq=2)})`, which decrements `stored.refCount` from `1 -> 0`, erases `id=1` from `OpValueCache`, and fires `user_cb({v(seq=2)}, expired=true)`! Meanwhile `N2, N3, N4` still hold live `id=1` (`seq=1`), and because their per-peer `ValueCache`s already reported `seq=1` earlier, subsequent `Listen` refreshes only carry `"re": [1]` (`refreshed_values`), which extends `ValueCache` expiry locally **without ever calling `OpValueCache::onValuesAdded` again**! Even if `seq=1` were re-sent, once `id=1` was erased from `OpValueCache::values`, a re-add would violate monotonicity by resurrecting stale `seq=1` after `seq=2`!
2. **ID-only push expiration lacks `seq` guard (`src/op_cache.cpp:58-75`)**:
   `OpValueCache::onValuesExpired(const std::vector<Value::Id>& vids, const system_clock::time_point& t)` (used by `DhtProxyClient::pushNotificationReceived`, `src/dht_proxy_client.cpp:1342-1359`) has no `seq` field and only skips expiration if `vit->second.updated > t` (strict `>`, not `>=`). Under wall-clock skew between proxy server and client or same-millisecond timestamps, a stale push expiration for `seq=1` decrements the `refCount` of `seq=2`!
3. **Evict-before-notify ordering bug in `Dht::storageStore` (`src/dht.cpp:1476-1482`)**:
   When remote storage exceeds `max_store_size`, `storageStore` inserts `vs`, runs `expireStore()` (which calls `storageRemoved` -> `tellListenerExpired` if `vs` itself is the evicted entry!), and **then** calls `storageChanged(..., value, true)` -> `tellListener(value)`! Remote listeners receive `expired` followed by `added` for a value that is already gone from the storage node.

## Failure Scenario

1. Listener `L` subscribes to `h` (`listen(h, cb)`), syncing with 4 storage nodes `N1..N4` holding `(id=42, seq=1)`.
2. Writer `W` announces edit `(id=42, seq=2)` while Antithesis partitions `W` from `N2..N4` so only `N1` receives `seq=2`. `L` observes `(id=42, seq=2, expired=false)`.
3. Antithesis partitions or kills `N1` (`N2..N4` remain healthy and reachable to `L`, holding unexpired `id=42`).
4. `L`'s `OpValueCache` drops `refCount` `1 -> 0` and emits `(id=42, expired=true)` — leaving `L`'s reconstructed active set empty even though `get(h)` on the live network still returns `id=42`!

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** as an Antithesis assertion. Notably, `tests/test_opcache.cpp:95-133` (`testEditResetsRefCount`) explicitly tests and codifies the `refCount = 1` reset in isolation (`"A expires v2 -> nobody known to hold it"`), overlooking that `B` still holds live `v1` on the network without ever re-triggering `onValuesAdded`!
- **Workload-side instrumentation**:
  Maintain the listener's materialized active map `active_view[vid]` from `listen` callbacks (`expired=false` inserts/updates; `expired=true` removes). Whenever `listen` emits `expired=true` for `vid` **before** `vid`'s earliest write TTL (`put_time + expiration`) has elapsed and while `>= 1` replica that acknowledged `vid` remains alive and reachable (`ANTITHESIS_STOP_FAULTS` check or cross-check against `get(h)`), assert `Always(!(listener_view_missing_vid && network_still_holds_vid), "listener_no_premature_expire_while_replicas_live")`.

## Key Observations

- `LISTEN_EXPIRE_TIME` is `30s` (`include/opendht/dht.h:96`), and synced `ValueCache` applies `2 * expiration` for values (`src/value_cache.h:155`), reverting to `1 * expiration` on unsync (`src/value_cache.h:119-128`) or explicit `"exp"` (`onValuesExpired`). Partitioning `N1` triggers `Node` request timeout (`~22s`, 3 retries) -> `listenStatus` unsync, or killing/quota-evicting `N1` emits explicit `"exp"`, reproducing within a 60-second window.

## Open Questions

- When `N1` holds `seq=2` and `N2..N4` still hold `seq=1`, if `N1` dies before `seq=2` replicates, should `OpValueCache` keep `(id, seq=2)` alive while `N2..N4` confirm live ownership of `id` (at `seq=1`), or emit `expired=true` for `seq=2`? `(needs human input)`

### Investigation Log

#### How does `OpValueCache` intend to handle `N1` expiring `seq=2` while `N2` still holds `seq=1`?

- **Examined:** `src/op_cache.h:35-80`, `src/op_cache.cpp:10-75`, `src/value_cache.h:90-245`, `tests/test_opcache.cpp:95-215`.
- **Found:** `tests/test_opcache.cpp:97-98` comments: `"A and B hold v1. A reports the edit v2: only A is known to hold v2, so the refcount restarts at 1."` And `testStaleExpireIgnored` (`lines 184-205`) verifies that `B` expiring `v1` does *not* expire `v2`. However, the authors did not test the symmetric failure where `A` disconnects while `B` *keeps* `v1` alive: `L` tells the application `id=1` has completely expired from the DHT, yet `get(h)` still returns `v1` from `B`!
- **Not found:** Any specification of whether `listen`'s presence/absence view is per-`Value::Id` or per-`(Value::Id, seq)` when replicas diverge.
- **Conclusion:** Tagged `(needs human input)` because unit test `testEditResetsRefCount` intentionally implemented `refCount = 1` on edit, creating a direct tension between per-version refcounting and key-level presence consistency.
