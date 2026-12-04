---
sut_path: .
commit: 441e26c897f071b102ad4a57a99a4cf033608251
updated: 2026-12-03
external_references:
  - path: doc/opendht-core-protocol.md
    why: User-authorized supplemental OpenDHT core protocol RFC draft ("The directory and Gemini's own rfc draft") consulted for candidate protocol behaviors, timers, and state-machine edge cases, independently verified against local source and tests.
---

# Property Relationships

## Write Durability, Refresh, & Quota Eviction Cluster
Properties: acked-put-retrievable, permanent-put-survives-expiry-and-churn, storage-accounting-and-quota-bounds, storage-maintenance-no-unreplicated-loss, persisted-state-survives-restart
Notes: All five properties share `Dht::storageStore` (`src/dht.cpp:1426-1486`), `Dht::onAnnounce` (`src/dht.cpp:2774-2834`), `Storage` / `StorageBucket` (`src/storage.h`), and `Dht::expireStore` (`src/dht.cpp:1580-1630`).
- **Causal / Failure Coupling:** Violations of `storage-accounting-and-quota-bounds` (e.g., `size_t` underflow in `total_store_size`) directly trigger catastrophic remote eviction in `expireStore()`, violating `acked-put-retrievable` and `permanent-put-survives-expiry-and-churn`.
- **Distinct Facets:** `acked-put-retrievable` tests one-shot write durability within `[0, expiration)`; `permanent-put-survives-expiry-and-churn` tests multi-TTL `Refresh` / `404` re-announcement (`storageRefresh`, `src/dht.cpp:2863-2893`); `storage-maintenance-no-unreplicated-loss` tests `maintainStorage` replication handoff (`src/dht.cpp:2164-2198`); `persisted-state-survives-restart` tests `saveState`/`loadState` (`exportValues`/`importValues`) across process restarts (`src/dht.cpp:2396-2476, 2915-2960`).

## Editable Sequence, Query Multiplexing, & Multi-Tier Listener Cache Cluster
Properties: signed-edit-monotonicity, get-callback-no-seq-regression, listener-no-premature-expire-with-live-replicas, listen-eventual-delivery-and-cancel-cleanup, single-stack-listen-token-valid-and-cancellable, where-select-query-and-multiplex-isolation
Notes: These properties cover the read/subscribe/query path across `Storage::store`, `ValueCache` (`src/value_cache.h`), `OpValueCache` / `SearchCache` (`src/op_cache.h/.cpp`), `Where`/`Select` (`src/value.cpp:576-600`), `SearchNode` (`src/search.h:197-285`), and `Dht::get` / `Dht::listen` (`src/dht.cpp:976-1240`).
- **Causal Precondition:** `single-stack-listen-token-valid-and-cancellable` (`src/dht.cpp:1063-1068`) is a direct precondition for `listen-eventual-delivery-and-cancel-cleanup` and `where-select-query-and-multiplex-isolation` whenever a subscriber runs on an IPv4-only or IPv6-only socket.
- **Query Multiplexing Coupling:** `where-select-query-and-multiplex-isolation` shares `SearchCache::getOp` (`src/op_cache.cpp:146-156`) and `SearchNode::listenStatus`/`getStatus` (`src/search.h`) with `listen-eventual-delivery-and-cancel-cleanup`, specifically isolating `Select::isSatisfiedBy` (`src/value.cpp:579`) and `canGet`/`isDone` `Sp<Query>` pointer mismatches from single-query delivery failures.
- **Safety vs. Liveness Pair:** `listener-no-premature-expire-with-live-replicas` (Safety: never falsely expire live values, e.g., on `OpValueCache` edit `refCount = 1` clobber or `storageStore` evict-before-notify) and `listen-eventual-delivery-and-cancel-cleanup` (Liveness: eventually deliver published values after healing) form the two sides of `listen` correctness.
- **Suspected Partial Dominance:** `signed-edit-monotonicity` checks global `seq` monotonicity across storage and `OpValueCache`, whereas `get-callback-no-seq-regression` isolates intra-operation `GetStatus::values` ping-pong (`src/dht.cpp:1187`) where replicas hold valid monotonic states at different lag points. Neither strictly dominates the other because `Dht::get` can regress in `seq` even when every storage node satisfies `signed-edit-monotonicity`.

## Token Error Handling & Peer Recovery Cluster
Properties: no-orphaned-pending-request-after-error-reply, token-rotation-recovery-reached, transient-error-no-permanent-peer-blackout, permanent-put-survives-expiry-and-churn, listen-eventual-delivery-and-cancel-cleanup
Notes: Shared code paths in `NetworkEngine::process` (`case MessageType::Error`, `src/network_engine.cpp:662, 678-695`), `Dht::onError` (`src/dht.cpp:2513-2536`), and `NetworkEngine::blacklist` (`src/network_engine.cpp:475-486`).
- **Reachability Prerequisite:** `token-rotation-recovery-reached` confirms that the workload actually drives `Error 401 UNAUTHORIZED` and `Error 404 NOT_FOUND` recovery paths; without hitting those paths, `no-orphaned-pending-request-after-error-reply` and `transient-error-no-permanent-peer-blackout` would remain unexercised on token errors.
- **Failure Mechanism Link:** Violating `no-orphaned-pending-request-after-error-reply` (specifically `Refresh + 401` erasing `req->tid` while leaving `req` `PENDING`) forces `requestStep` to expire the `Node` after 3 retries, degrading `transient-error-no-permanent-peer-blackout` and `permanent-put-survives-expiry-and-churn`.

## Dual-Stack Bootstrap, Routing Admission, & Transport Cluster
Properties: dual-stack-bootstrap-convergence, bootstrap-ping-reply-source-binding, routing-table-excludes-clients-and-wrong-network, fragmented-payload-integrity-and-bounded-buffers
Notes: Shared code paths in `NetworkEngine` (`src/network_engine.cpp`), `RoutingTable` (`src/routing_table.cpp`), `Dht::bootstrap` / `updateStatus` (`src/dht.cpp:35-65, 2241-2309`), and `UdpSocket` (`src/network_utils.cpp`).
- **Causal Dependency:** `bootstrap-ping-reply-source-binding` (`src/network_engine.cpp:651-656`) protects initial bootstrap `Ping` accuracy, which feeds `dual-stack-bootstrap-convergence`. Similarly, `fragmented-payload-integrity-and-bounded-buffers` underpins `acked-put-retrievable` and `encrypted-value-confidentiality-and-delivery` whenever values exceed `MAX_PACKET_VALUE_SIZE` (`600` bytes, e.g., X.509 `CERTIFICATE_TYPE` blobs).

## Cryptographic Ownership & Confidentiality Cluster
Properties: unauthorized-mutation-rejected, signed-edit-monotonicity, encrypted-value-confidentiality-and-delivery
Notes: Shared code paths in `SecureDht` (`src/securedht.cpp:40-49, 114-285, 348-475`) and `Value` crypto routines (`src/value.cpp`, `src/crypto.cpp`).
- **Dependency on Fragmented Transport & Durability:** X.509 certificates (`CERTIFICATE_TYPE`) published by `SecureDht` exceed `600` bytes, so `encrypted-value-confidentiality-and-delivery` (cold `findCertificate`) implicitly exercises `fragmented-payload-integrity-and-bounded-buffers` and `permanent-put-survives-expiry-and-churn`.

## Worker Loop, Callback Re-Entrancy, Socket Locking, & Lifecycle Cluster
Properties: socket-error-rebind-no-deadlock, connecting-state-and-stall-progress, graceful-shutdown-drains-ops-cleanly, runner-callback-reentrancy-and-execution-context-safety
Notes: Shared concurrency primitives in `DhtRunner` (`src/dhtrunner.cpp:216-340, 670-745, 832-867`), `UdpSocket` (`src/network_utils.cpp:176-332`), and `ExecutionContext` (`include/opendht/thread_pool.h:122-160`).
- **Dominance on Liveness:** Either a `UdpSocket::lock` deadlock (`socket-error-rebind-no-deadlock`) or an inline callback `dht_mtx` self-lock (`runner-callback-reentrancy-and-execution-context-safety`) freezes `dht_thread` completely, causing secondary failures in `connecting-state-and-stall-progress`, `graceful-shutdown-drains-ops-cleanly`, and all Liveness (`Sometimes`) properties on that node.
- **Shared `ExecutionContext` Mechanism:** `runner-callback-reentrancy-and-execution-context-safety` and `graceful-shutdown-drains-ops-cleanly` both exercise `ExecutionContext::SharedState`, with the former isolating rapid `stop()` (`destroy(false)`) races in `DhtProxyServer`/`DhtProxyClient` and async DNS bootstrap.

## Higher-Level Layered Subsystems Cluster (Proxy & PHT)
Properties: proxy-session-parity-and-thread-safety, pht-split-and-lookup-completeness, runner-callback-reentrancy-and-execution-context-safety, where-select-query-and-multiplex-isolation, single-stack-listen-token-valid-and-cancellable, listener-no-premature-expire-with-live-replicas, acked-put-retrievable
Notes: Both `DhtProxyServer`/`DhtProxyClient` and `indexation::Pht` are layered atop `DhtRunner::get`/`put`/`listen`, `Where` queries, and `ExecutionContext`.
- **Causal Propagation:** `Pht::checkPhtUpdate` (`src/indexation/pht.cpp:515`) depends on re-entrant `DhtRunner::listen` -> `put` callbacks and `Where` queries to migrate entries during leaf splits (`Pht::split`); thus any failure of `single-stack-listen-token-valid-and-cancellable`, `listen-eventual-delivery-and-cancel-cleanup`, or `where-select-query-and-multiplex-isolation` directly causes `pht-split-and-lookup-completeness` to lose split entries, while `DhtProxyServer`/`DhtProxyClient` session teardown relies on `runner-callback-reentrancy-and-execution-context-safety`.
