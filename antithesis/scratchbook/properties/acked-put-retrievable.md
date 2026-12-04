# acked-put-retrievable — Acknowledged Puts Are Retrievable From Live Replicas

- **Priority:** High
- **Type:** Safety
- **Primary Assertion:** `Always` (`"acked_put_retrievable_from_live_replica"`)
- **Surfaced by Focuses:** Focus 1 (Data Integrity), Focus 4 (Protocol Contracts), Focus 7 (Distributed Coordination)

## Evidence Trail & Relevant Code Paths

`DhtRunner::put` (`include/opendht/dhtrunner.h:221-230`, `src/dht.cpp:1098-1148`) exposes `DoneCallback(bool ok, const std::vector<Sp<Node>>& nodes)` to signal completion of announcing a value to the Kademlia keyspace. However, tracing the wire path reveals multiple silent drop points after which the peer still returns a positive `Reply` (`sendValueAnnounced`):

1. **Unconditional positive wire ACK (`src/network_engine.cpp:765-774`)**:
   In `NetworkEngine::process` (`case ParsedMessage::Type::AnnounceValue`), `onAnnounce(...)` is invoked, and unless `onAnnounce` throws `DhtProtocolException`, `NetworkEngine` loops over every `v` in `msg->values` and calls `sendValueAnnounced(from, msg->tid, v->id)`.
2. **Silent drops inside `Dht::onAnnounce` (`src/dht.cpp:2774-2834`) & `Dht::storageStore` (`src/dht.cpp:1426-1486`)**:
   - **Target distance guard (`src/dht.cpp:2789-2797`)**: If `closest_nodes.size() >= TARGET_NODES (8)` in either `dht4.buckets` or `dht6.buckets` and `id.xorCmp(closest_nodes.back()->id, myid) < 0`, `onAnnounce` returns `{}` without storing and without throwing.
   - **Wall-clock skew (`src/dht.cpp:2787`, `1438`)**: One-shot `AnnounceValue` packs `"c": to_time_t(created)` (`src/network_engine.cpp:1465`). If a storage node's `system_clock` is ahead of the announcer by more than `getType(v->type).expiration`, `from_time_t` maps `created` into the past such that `expiration < now`, and `storageStore` returns `false` silently.
   - **Type/edit policy rejection (`src/dht.cpp:2803-2828`)**: If `storePolicy` or `editPolicy` rejects `v`, `onAnnounce` skips storing `v` without throwing.
   - **Key count and per-key value caps (`src/dht.cpp:1442`, `src/storage.h:97, 250`)**: If `store.size() >= max_store_keys` or `Storage::values.size() >= Storage::MAX_VALUES` (`65536`), `storageStore` returns `false` / `nullptr` silently.
   - **Immediate remote quota eviction (`src/dht.cpp:1476-1481`)**: If `total_store_size - local_store_quota->size() > max_store_size`, `expireStore()` evicts the oldest value from the largest IP bucket — which can immediately evict the value just inserted.
3. **Completion callback (`src/dht.cpp:668-675`, `src/search.h:654-682`)**:
   `Search::checkAnnounced` returns true even when `acked` is empty (for instance, if all candidate nodes expired or `nodes` is empty), and line `673` invokes `a.callback(not sr->expired, nodes)` — passing `ok = true` whenever `!sr->expired`.

*(Supplemental RFC draft lead `doc/opendht-core-protocol.md` §5.5 noted unconditional `AnnounceValue` replies on storage limit/policy failure; local C++ inspection independently confirmed this and additionally uncovered the distance-guard drop, wall-clock skew drop, and empty-nodes `ok=true` completion.)*

## Failure Scenario

1. Client `C` calls `put(h, v, done_cb)` on a network experiencing asymmetric routing table divergence, storage quota pressure (`max_store_size`), or wall-clock skew across containers.
2. Each target replica receives `AnnounceValue`, drops `v` in `onAnnounce` / `storageStore`, and still responds with `Reply { "id": ..., "vid": [v->id] }`.
3. `C` marks `a_status.second = req` (`ack'd`) for all target nodes and invokes `done_cb(true, nodes)`.
4. `C` shuts down or another node `R` performs `get(h)` after network faults cease (`ANTITHESIS_STOP_FAULTS`): `get(h)` returns empty despite `done_cb(true, nodes)` and all reported `nodes` remaining alive and within `ValueType::expiration`.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** as an Antithesis assertion. `tests/test_dhtrunner.cpp` tests basic 2-node localhost `put`/`get`, and `tests/test_storage.cpp` tests quota eviction expecting data loss (`storeValues < N`) without checking `put` callback `ok` status against retrievability.
- **Workload-side instrumentation**:
  Record `(h, v->id, payload_hash, ack_steady_ts, reported_nodes)` whenever `put` invokes `done_cb(true, nodes)` with `!nodes.empty()` under non-quota-exhausting workload parameters. While `now < ack_steady_ts + expiration - margin` and at least one node in `reported_nodes` has not been killed, perform a `get(h)` from an independent reader node (during `ANTITHESIS_STOP_FAULTS` quiescent windows) and assert `Always(found_matching_value, "acked_put_retrievable_from_live_replica")`.
- **Optional SUT-side instrumentation**:
  In `Dht::onAnnounce` (`src/dht.cpp:2832`), track a counter or emit a structured event when `onAnnounce` returns fewer `ValueStorage` entries than `v.size()` so false-positive `sendValueAnnounced` replies are directly observable as branch hints.

## Key Observations & Fault Dependencies

- **Clock jitter**: Antithesis clock jitter is disabled by default; enabling wall-clock skew between containers directly exercises the `to_time_t(created)` / `from_time_t` drop path (`src/dht.cpp:2787, 1438`).
- **Node termination & `TARGET_NODES = 8` topology note**: Node termination is disabled by default; if enabled, the workload tracker must exclude puts whose entire `reported_nodes` replica set was terminated (and announcer stopped). Additionally, because the baseline topology has 5 persistent SUT containers (`< TARGET_NODES = 8`), include a workload phase that spawns `>= 4` temporary non-client `DhtRunner` peers inside `workload-driver` (`>= 9` total routing peers) to reach `onAnnounce`'s `closest_nodes.size() >= TARGET_NODES` XOR-distance drop branch (`src/dht.cpp:2792`).

## Open Questions

- Should `put`'s `DoneCallback(true, nodes)` guarantee that at least one remote replica actually stored the value, or is best-effort RPC completion (even when every remote replica drops `onAnnounce` due to quota/policy/distance) intentional? `(needs human input)`

### Investigation Log

#### Should `put`'s `DoneCallback(true, nodes)` guarantee that at least one remote replica actually stored the value, or is best-effort RPC completion intentional?

- **Examined:** `include/opendht/dhtrunner.h:221-230`, `include/opendht/dht_interface.h`, `src/dht.cpp:618-747, 1426-1486, 2774-2834`, `src/search.h:654-682, 811-824`, `src/network_engine.cpp:765-774`, `tests/test_storage.cpp:58-92`, and `doc/opendht-core-protocol.md` §5.5.
- **Found:** `dhtrunner.h:223` documents `cb` simply as `"Callback triggered when the put operation is completed"`. In `tests/test_storage.cpp:68-82`, `put` callbacks all complete while remote `max_store_size` evicts half the values. Meanwhile, `onAnnounce` throws `DhtProtocolException` (producing a wire `Error` instead of `sendValueAnnounced`) for invalid `token` or `INVALID_ID`, but returns `{}` silently for quota, policy, and XOR-distance rejections, and `Search::announce` passes `ok = !sr->expired` even if `nodes` is empty.
- **Not found:** Any design doc or API contract clarifying whether silent remote rejection returning `sendValueAnnounced` + `DoneCallback(true, nodes)` is an intentional anti-enumeration/Kademlia choice or an accidental protocol bug.
- **Conclusion:** Tagged `(needs human input)`. Under non-adversarial capacity (below `max_store_size` / `max_store_keys` with valid policy), `Always` retrievability should hold unconditionally; maintainer input determines whether quota/distance rejections should return wire `Error` / `ok=false`.
