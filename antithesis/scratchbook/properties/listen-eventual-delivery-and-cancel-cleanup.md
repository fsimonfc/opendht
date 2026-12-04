# listen-eventual-delivery-and-cancel-cleanup — Active Listeners Eventually Observe Published Values and Cease Delivery After Cancellation

- **Priority:** High
- **Type:** Liveness
- **Primary Assertion:** `Sometimes` (`"active_listener_eventually_observes_published_value"`)
- **Surfaced by Focuses:** Focus 4 (Protocol Contracts), Focus 7 (Distributed Coordination), Focus 8 (Lifecycle Transitions)

## Evidence Trail & Relevant Code Paths

Real-time pub/sub (`DhtRunner::listen` / `cancelListen`, `src/dhtrunner.cpp:801-853`, `src/dht.cpp:1022-1096`) relies on a multi-step asynchronous pipeline:
1. `Dht::listen` creates an `OpValueCache` wrapper (`src/dht.cpp:1049`), registers a local storage listener (`storageAddListener`), and calls `listenTo(id, AF_INET, ...)` and `listenTo(id, AF_INET6, ...)` (`src/dht.cpp:1063-1064`).
2. `SearchCache::listen` (`src/op_cache.h:193-218`) deduplicates identical `Query` subscriptions into a shared `OpCache`, starting an upstream `Search::listen` (`searchSendListen` -> `NetworkEngine::sendListen` to up to `LISTEN_NODES = 4` closest synced peers).
3. When network faults sever the connection or rotate peer tokens (`Error 401`), `Dht::onError` (`src/dht.cpp:2513-2536`) flushes tokens, closes the `Node::Socket`, marks `ValueCache::onSynced(false)`, and schedules `nextSearchStep` immediately to re-acquire tokens and re-establish `Listen` sockets.
4. On `cancelListen(h, gtoken)` (`src/dht.cpp:1074-1096`, `src/op_cache.h:129-144, 242-265`), the user callback is detached immediately from `OpCache::listeners`, while the upstream `Search::listen` remains open for `OP_MARGIN = 60s` before `Dht::expireSearches` / `opExpirationJob` tears down the remote `Node::Socket`.

## Failure Scenario

1. Under asymmetric packet drops, node churn, or token rotation (`401`), `SearchNode::listenStatus` fails to re-open a `Socket` after `onError` or `Node::setExpired()`, leaving `listen` permanently unsynced so newly `put` values never reach the subscriber even after `ANTITHESIS_STOP_FAULTS`.
2. Alternatively, on cancellation (`cancelListen`), stale queued callbacks on `dht_thread` or leaked upstream listeners (`src/dht.cpp:1065-1068` on single-stack, or `DhtProxyServer::listeners_` connection-ID overwrite at `src/dht_proxy_server.cpp:855`) continue invoking callbacks or fail to clean up after `OP_MARGIN`.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** as an Antithesis assertion (`tests/test_dhtrunner.cpp` and `tests/test_dhtproxy.cpp` only test `listen` on lossless loopback).
- **Assertion choice (`Sometimes`)**: Under active packet loss or full network partition, pub/sub delivery cannot occur instantaneously; once faults heal (`ANTITHESIS_STOP_FAULTS`), delivery of published unexpired values to active subscribers is a progress/liveness guarantee that must succeed (`Sometimes(all_active_listeners_converged_after_heal, "active_listener_eventually_observes_published_value")`). Pair with a post-cancel safety check (`Always(!callback_invoked_after_cancel_complete, "cancelled_listener_receives_no_further_callbacks")` once `cancelListen` has been processed on `dht_thread`).

## Key Observations & Fault Dependencies

- **Permanent Missed-Update Hazard on Surviving `socket_id` (`src/dht.cpp:1502-1519`, `src/network_engine.cpp:1556`, `src/storage.h:304`, `src/dhtrunner.cpp:741-756`)**:
  - `Storage::expire` (`src/storage.h:304`) retains remote `Storage::listeners[node][socket_id]` for **`Node::NODE_EXPIRE_TIME` (`10 minutes`, NOT `LISTEN_EXPIRE_TIME = 30s`!)**.
  - Meanwhile, `NetworkEngine::sendUpdateValues` uses an empty no-op `on_expired` callback (`src/network_engine.cpp:1556`), and when the subscriber's periodic `Listen` refresh arrives with an already-registered `socket_id` (`l != node_listeners.end()`), `Dht::storageAddListener` (`src/dht.cpp:1518-1519`) only refreshes the timestamp **without re-sending stored values** (`Dht::onListenDone` at `src/dht.cpp:2746` also skips `searchSendGetValues` once `sr->done == true`).
  - Therefore, injecting **container CPU pauses `> 650ms`** (triggering `RX_QUEUE_MAX_DELAY` mass packet discard in `DhtRunner::loop_()`, `src/dhtrunner.cpp:741-756`) or **~22s asymmetric `storage -> subscriber` packet drops** causes `UpdateValue` retries to expire while `socket_id` remains registered, permanently blackholing `V_new` from the subscriber even after `ANTITHESIS_STOP_FAULTS`!
- **Cleanup Timing**: In short (<5m) Antithesis runs, assert local `OpCache` teardown after `> OP_MARGIN` (`65s`, `src/op_cache.h:20`); remote `Storage::listeners` cleanup requires `OP_MARGIN (60s) + NODE_EXPIRE_TIME (600s) = 660s` (`11m`) and SUT-side/diagnostic inspection (`src/storage.h:92, 304`).

## Open Questions

- None

### Investigation Log

#### Can user `listen` callbacks still fire after `DhtRunner::cancelListen(h, token)` returns to the caller?

- **Examined:** `src/dhtrunner.cpp:832-853`, `src/dht.cpp:1074-1096`, `src/op_cache.h:129-144`.
- **Found:** `DhtRunner::cancelListen(h, token)` (`src/dhtrunner.cpp:832`) is **asynchronous**: it enqueues a lambda onto `pending_ops` and returns `void` immediately (taking a `std::shared_future<size_t>` token)! Callbacks can legitimately fire on `dht_thread` *until* that queued `cancelListen` op executes on `dht_thread` (and remember `pending_ops` is paused while `status == Connecting`, `src/dhtrunner.cpp:676`!). Once executed on `dht_thread`, `OpCache::listeners.erase(token)` runs synchronously on the same `dht_thread` that dispatches callbacks, so zero callbacks should occur *after* a subsequent barrier op on `dht_thread`!
- **Conclusion:** Question resolved; workload instrumentation must sequence any post-cancel non-delivery check after `dht_thread` processes the queued `cancelListen` (e.g., after a round-trip op or SUT hook), not immediately upon `DhtRunner::cancelListen()` return.
