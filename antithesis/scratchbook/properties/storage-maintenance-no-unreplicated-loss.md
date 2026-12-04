# storage-maintenance-no-unreplicated-loss — Storage Maintenance Never Wipes Values Without Live Closer Replicas

- **Priority:** High
- **Type:** Safety
- **Primary Assertion:** `AlwaysOrUnreachable` (`"storage_maintenance_preserves_value_availability"`)
- **Surfaced by Focuses:** Focus 3 (Failure Recovery), Focus 7 (Distributed Coordination)

## Evidence Trail & Relevant Code Paths

When `maintain_storage` is enabled (`dht::Config::maintain_storage = true` by default in `dhtnode` and `SecureDht::Config` when configured), `Dht::dataPersistence` (`src/dht.cpp:2150-2161`) runs every `MAX_STORAGE_MAINTENANCE_EXPIRE_TIME` (`10 minutes`, `include/opendht/dht.h:95`), and `Dht::shutdown` (`src/dht.cpp:2902-2929`) also invokes `maintainStorage(*it, true, cb)` when graceful shutdown migration is requested.

Inspection of `Dht::maintainStorage` (`src/dht.cpp:2164-2198`) reveals three compounding data-loss and listener-consistency hazards:

1. **Synchronous local wipe before asynchronous `announce()` completes (`src/dht.cpp:2189-2195`)**:
   ```cpp
   bool want4 = maintain(AF_INET), want6 = maintain(AF_INET6);
   if (not want4 and not want6) {
       auto diff = storage.second.clear(storage.first);
       total_store_size += diff.size_diff;
       total_values += diff.values_diff;
   }
   ```
   `maintain(af)` sets `want = false` whenever `buckets(af)` is non-empty and `(force || storage.first.xorCmp(nodes.back()->id, myid) < 0)`. Notice that on a dual-stack node where both `dht4.buckets` and `dht6.buckets` have `>= 1` closer good node (note: `findClosestNodes` defaults to `count = TARGET_NODES = 8`, so even **1 closer node** in a sparse `< 8`-node routing table makes `nodes.back()->id` closer than `myid`!), `!want4 && !want6` is **true**! `maintainStorage` then **immediately wipes `storage.second` locally** before a single UDP packet from `announce(...)` has been acknowledged — or even sent! If those `announce` RPCs fail under packet loss or target quota limits, the data is permanently lost.
2. **Values with `< 10 minutes` remaining TTL are NOT announced, yet ARE wiped (`src/dht.cpp:2174-2179`)**:
   `if (force || value.created + vt.expiration > now + MAX_STORAGE_MAINTENANCE_EXPIRE_TIME)` skips `announce(...)` for any non-forced value whose remaining lifetime is `<= 10 minutes` (which is **100% of default `USER_DATA` values**, since `USER_DATA.expiration == 10 minutes` and `created <= now`!). Yet `want` is still set to `false` (`line 2181`), so `storage.second.clear(storage.first)` unconditionally deletes all of those un-announced values!
3. **Listeners are never notified on `clear()` (`src/storage.h:269-280`)**:
   `Storage::clear()` erases `values` and `store_bucket` quota entries directly without calling `Dht::storageRemoved`, so neither `st.local_listeners` nor remote `st.listeners` receive expiration updates.

## Failure Scenario

1. A cluster starts with 4 dual-stack nodes; Client puts `USER_DATA` (`expiration = 10m`) or a custom `ValueType` (`expiration = 12m`) onto key `h`, which lands on node `N_far`.
2. Closer dual-stack nodes join `N_far`'s IPv4 and IPv6 routing tables, and `dataPersistence(h)` fires at `+10m` (or `shutdown` runs `maintainStorage` under packet loss).
3. `N_far` either skips `announce` (remaining TTL `<= 10m`) or fires async `announce` while immediately calling `storage.second.clear(h)`. Packet loss drops the `announce` packets (or no `announce` was sent at all), and `get(h)` across the entire cluster now returns empty before the value's true TTL elapsed.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** in both production code and `tests/` (zero unit tests cover `dataPersistence` / `maintainStorage`).
- **Assertion choice (`AlwaysOrUnreachable`)**: Storage maintenance only executes when `maintain_storage` is enabled and `dataPersistence` or graceful `shutdown` triggers `maintainStorage` with `!want4 && !want6`. When that path runs, every unexpired value wiped locally must remain retrievable from the cluster after convergence; if a workload does not trigger maintenance, `AlwaysOrUnreachable` avoids a vacuous failure (paired with a reachability check in maintenance workloads).
- **SUT-side / Workload-side instrumentation**:
  To avoid both the `10-minute` `MAX_STORAGE_MAINTENANCE_EXPIRE_TIME` wait and cross-container state blind spots, run an ephemeral non-client dual-stack storage `DhtRunner` **inside `workload-driver`** (or expose a diagnostic control endpoint on `opendht-sut-node`), populate values on it, bring closer SUT nodes online, and call **`DhtRunner::shutdown(done_cb, false)`** (`src/dht.cpp:2913`), which executes `maintainStorage(*it, true, ...)` in **< 2 seconds** while keeping ground-truth keys in-process! After `ANTITHESIS_STOP_FAULTS`, verify via `get(h)` from a surviving node that each unexpired `vid` is still present: `AlwaysOrUnreachable(value_still_retrievable, "storage_maintenance_preserves_value_availability")`.

## Key Observations

- Because `MAX_STORAGE_MAINTENANCE_EXPIRE_TIME` is hardcoded to `10 minutes` (`include/opendht/dht.h:95`), exercising periodic `dataPersistence` requires either a `> 10m` virtual-time Antithesis run or triggering `DhtRunner::shutdown(cb)` (without `stop = true`), which invokes `Dht::shutdown` -> `maintainStorage(*it, true, ...)` immediately (`src/dht.cpp:2913`)!

## Open Questions

- Is `maintainStorage` intentionally discarding values with `<= 10 minutes` remaining lifetime (including all default `USER_DATA` values) without re-announcing them when closer nodes exist, or is the `MAX_STORAGE_MAINTENANCE_EXPIRE_TIME` check inverted/miscalibrated relative to `USER_DATA.expiration`? `(needs human input)`

### Investigation Log

#### Is `maintainStorage` intentionally discarding values with `<= 10 minutes` remaining lifetime without re-announcing them?

- **Examined:** `include/opendht/dht.h:95`, `include/opendht/value.h:97`, `include/opendht/default_types.h`, `src/dht.cpp:1446-1447, 2150-2198, 2902-2929`.
- **Found:** `MAX_STORAGE_MAINTENANCE_EXPIRE_TIME` is `10 minutes` (`dht.h:95`), identical to `ValueType::USER_DATA.expiration` (`10 minutes`, `default_types.h:57`). When a new `Storage` entry is created (`dht.cpp:1446`), `maintenance_time = now + 10min`. For `IM_MESSAGE` (`5min`) and `USER_DATA` (`10min`), `created + vt.expiration > now + 10min` is **always false** (`created <= now`), so periodic `maintainStorage` only ever re-announces long-TTL types like `CERTIFICATE_TYPE` (`7 days`), while wiping *all* `Storage` values if `!want4 && !want6` and another fresh value kept `store[h]` open past `10min`. Furthermore, `findClosestNodes(h, now)` returns `< 8` nodes when the routing table has `< 8` nodes total, yet `maintainStorage` only checks `!nodes.empty()` (`line 2171`) rather than `nodes.size() >= TARGET_NODES` (unlike `onAnnounce` at `line 2792` which checks `closest_nodes.size() >= TARGET_NODES`!).
- **Not found:** Any comment or test explaining why `maintainStorage` omits `nodes.size() >= TARGET_NODES` and wipes `< 10min` remaining-TTL values locally.
- **Conclusion:** Tagged `(needs human input)` for product intent on `< 10min` maintenance cutoff; the sparse-table (`< 8` nodes) premature local wipe and pre-ACK `clear()` are confirmed defects testable via `AlwaysOrUnreachable`.
