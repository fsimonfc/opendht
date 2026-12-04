---
sut_path: .
commit: 441e26c897f071b102ad4a57a99a4cf033608251
updated: 2026-12-03
external_references:
  - path: doc/opendht-core-protocol.md
    why: User-authorized supplemental OpenDHT core protocol RFC draft ("The directory and Gemini's own rfc draft") consulted for candidate protocol behaviors, timers, and state-machine edge cases, independently verified against local source and tests.
---

# Evaluation Lens 3: Implementability

## Detailed Analysis

### 1. Observability & Cross-Container Coordination Constraints

- **White-Box SUT State vs. Black-Box Workload Checks (`storage-maintenance-no-unreplicated-loss`, `storage-accounting-and-quota-bounds`, `listen-eventual-delivery-and-cancel-cleanup`)**:
  - `storage-maintenance-no-unreplicated-loss` proposes logging `(h, vid, expiration)` inside `Dht::maintainStorage` on SUT containers and later calling `get(h)` from `workload-driver`. Without an out-of-band diagnostic channel (or running the shutting-down storage `DhtRunner` inside `workload-driver` / reading a shared JSON status endpoint on `opendht-sut-node`), `workload-driver` cannot know which keys `dht-node-1` wiped internally!
  - Similarly, `listen-eventual-delivery-and-cancel-cleanup` checks *"all remote listener entries (`Storage::listeners`) expire cleanly"* after `OP_MARGIN = 60s` + `LISTEN_EXPIRE_TIME = 30s` (`90s` total!). `Storage::listeners` is private inside `Dht::store` (`src/storage.h:99`) and not exposed via `DhtRunner` public APIs (`getStorageLog` only prints summary counts). Observing remote listener cleanup either requires SUT-side instrumentation or exposing listener count on `opendht-sut-node`'s diagnostic endpoint.
- **SUT Instrumentation Coupling (`libopendht` Private Headers)**:
  - `Storage`, `Search`, `SearchNode`, `OpCache`, `OpValueCache`, `ValueCache`, and `ParsedMessage` live in `src/*.h` (**private** internal headers, not installed under `include/opendht/`). Therefore, white-box `Always`/`Unreachable`/`Reachable` assertions for `storage-accounting-and-quota-bounds`, `no-orphaned-pending-request-after-error-reply`, `routing-table-excludes-clients-and-wrong-network`, and `bootstrap-ping-reply-source-binding` **cannot** live solely in an external wrapper binary — they require compile-time hooks inside `src/` (which is planned for the harness phase, not this research pass, and must be clearly flagged as requiring `src/` instrumentation).

### 2. Deployment Topology vs. Kademlia `TARGET_NODES = 8` Preconditions

- **`acked-put-retrievable` (`P0`) Distance-Guard Branch Requires `>= 9` Total Routing Peers**:
  - `deployment-topology.md` deploys 5 persistent SUT Kademlia containers (`dht-bootstrap`, `dht-node-1..3`, `dht-proxy`).
  - In `Dht::onAnnounce` (`src/dht.cpp:2792`), `closest_nodes.size() >= TARGET_NODES` (`8`) is **false** whenever a storage node's routing table contains fewer than 8 good peers! With 5 persistent containers, `closest_nodes.size() <= 4`, so the silent target-distance rejection branch of `onAnnounce` is unreachable unless a workload command spins up `>= 4` temporary non-client `DhtRunner` peers inside `workload-driver`.

### 3. Hardcoded Long Timers vs. Antithesis Timeline Budgets

- **`no-orphaned-pending-request-after-error-reply` (`P1`) — `401 UNAUTHORIZED` on `Refresh`**:
  - Waiting for `rotateSecrets` (`15–45 minutes` twice = `30–90 minutes`, `src/dht.cpp:1599`) to invalidate a `Refresh` token exceeds typical fast Antithesis timeline budgets.
  - **Implementable fast trigger**: Because `Dht::saveState` (`src/dht.cpp:2905`) omits `secret` and `old_secret`, **restarting `dht-bootstrap` or `dht-node-2` on its static container IP/port immediately invalidates all cached write tokens in `< 1s`**! Combined with registered `ValueType(100, expiration = 15s)` (which sends `Refresh` after `15s - 10s = 5s`), `Refresh -> Error 401` triggers within **5–10 seconds** instead of 45 minutes! This fast trigger should be documented directly on `no-orphaned-pending-request-after-error-reply`.
- **`storage-maintenance-no-unreplicated-loss` (`P1`) — `MAX_STORAGE_MAINTENANCE_EXPIRE_TIME = 10m`**:
  - Periodic `dataPersistence` takes 10 minutes to fire (`src/dht.cpp:1446`), whereas calling `DhtRunner::shutdown(done_cb, false)` (or adding a control hook to trigger graceful handoff / running a 6th ephemeral `DhtRunner` inside `workload-driver` and calling `shutdown(cb, false)` after closer nodes join) exercises `maintainStorage` synchronously in **< 2 seconds** while keeping ground-truth keys in-process!

### 4. Python Cython (`python/opendht.pyx`) vs. C++ API Availability

- Direct verification of `python/opendht.pyx` confirms:
  - **Available in Python Cython**: `DhtRunner`, `DhtConfig` (`persist_path`, `setBound(bind4, bind6)`, `setProxyInfo`), `registerType`, `ValueType`, `Where`, `Select`, `Query`, `Identity`, `Pht` (`cdef class Pht` IS exposed in `python/opendht.pyx` — correcting `deployment-topology.md`'s note!).
  - **Missing in Python Cython (C++-only)**: `NodeConfig::max_store_size`, `max_local_store_size`, `max_store_keys`, `DhtRunner::pushNotificationReceived`, `DhtRunner::exportValues` / `importValues`, and `ExecutionContext`.
  - **Consequence**: `opendht-sut-node` in SUT containers **must** be a small C++ binary (not Python) so `dht-node-3` can set `max_store_size` / `max_local_store_size` / `max_store_keys`, and `workload-driver` needs a small C++ helper (`helper_proxy_cpp`) to drive `DhtProxyClient::pushNotificationReceived` (`proxy-session-parity-and-thread-safety`) and direct `exportValues`/`importValues` (`persisted-state-survives-restart`).

---

## Structured Summary

### Findings

1. **Properties**: `storage-maintenance-no-unreplicated-loss`, `listen-eventual-delivery-and-cancel-cleanup`
   - **Scope**: Property-specific
   - **Concern**: Workload assertions reference internal SUT state (`maintainStorage` wiped keys, remote `Storage::listeners` map) that `workload-driver` cannot observe across containers without either a diagnostic control endpoint on `opendht-sut-node`, SUT-side assertions, or in-process ephemeral `DhtRunner` execution; additionally, `OP_MARGIN (60s) + LISTEN_EXPIRE_TIME (30s)` requires a `> 95s` wait window for remote listener cleanup.
   - **Evidence**: `src/storage.h:99` (`Storage::listeners` is private), `src/dht.cpp:2164-2198` (`maintainStorage`), `src/op_cache.h:20` (`OP_MARGIN = 60s`).
   - **Suggested action**: Update `storage-maintenance-no-unreplicated-loss` to drive graceful `shutdown(cb, false)` on an in-process storage `DhtRunner` (or query `opendht-sut-node` diagnostics) so wiped keys are known without waiting 10 minutes; update `listen-eventual-delivery-and-cancel-cleanup` to specify SUT-side/diagnostic observation and a `> 95s` quiescence window for full remote listener expiry.

2. **Properties**: `acked-put-retrievable`
   - **Scope**: Property-specific
   - **Concern**: The 5-SUT-container baseline in `deployment-topology.md` has `< 8` peers per routing table, so `onAnnounce`'s `closest_nodes.size() >= TARGET_NODES (8)` silent-drop branch (`src/dht.cpp:2792`) cannot execute unless ephemeral non-client `DhtRunner` peers are added during the test.
   - **Evidence**: `include/opendht/dht.h:86` (`TARGET_NODES = 8`), `src/dht.cpp:2792`.
   - **Suggested action**: Refine `acked-put-retrievable`'s `Test Sketch` to spawn 4 lightweight non-client `DhtRunner`s inside `workload-driver` when specifically targeting the 8-node XOR-distance rejection path.

3. **Properties**: `no-orphaned-pending-request-after-error-reply`
   - **Scope**: Property-specific
   - **Concern**: Natural `rotateSecrets` token invalidation on `Refresh` takes `30–90 minutes`, impractical for short Antithesis timelines unless triggered via static-IP container restart + fast `15s` `ValueType`.
   - **Evidence**: `src/dht.cpp:1599` (`rotateSecrets` `15–45m`), `src/dht.cpp:2905` (`DhtState` omits `secret`/`old_secret`).
   - **Suggested action**: Refine `no-orphaned-pending-request-after-error-reply`'s `Test Sketch` to restart `dht-node-2` (`persist_path` enabled, static IP/port) while a permanent `ValueType(100, 15s)` `put` is active, deterministically triggering `Refresh -> Error 401` within ~5–10 seconds.

4. **Properties**: `storage-accounting-and-quota-bounds`, `persisted-state-survives-restart`, `proxy-session-parity-and-thread-safety` (and `deployment-topology.md` SDK note)
   - **Scope**: Catalog-wide
   - **Concern**: `python/opendht.pyx` exposes `Pht`, `Where`, `Select`, and `setBound`, but **omits** `max_store_size`, `max_local_store_size`, `max_store_keys`, `pushNotificationReceived`, and `exportValues`/`importValues`; meanwhile internal headers (`src/storage.h`, `src/op_cache.h`, `src/search.h`) require compile-time `src/` hooks for white-box SUT assertions.
   - **Evidence**: `python/opendht.pyx` class/method inventory vs. `include/opendht/dht.h:61-68` and `src/*.h`.
   - **Suggested action**: Correct `deployment-topology.md` (`Pht` *is* in Python, while quotas, `pushNotificationReceived`, and `exportValues`/`importValues` require C++ `opendht-sut-node` / `helper_proxy_cpp`), and note compile-time `src/` hook requirements on white-box properties.

### Passes

- Fast-TTL `ValueType(100, 15s)` registration on all SUT nodes plus default `public_stable = false` (`LISTEN_EXPIRE_TIME = 30s`) brings nearly all TTL, `ValueCache` grace, and listener refresh loops inside a 60–120 second Antithesis timeline.
- Embedding the mock HTTP push gateway directly inside `workload-driver` (`:8090`) makes push-notification assertions synchronous and race-free to observe.

### Uncertainties

- Exact C++ Antithesis SDK link flags and whether `-DOPENDHT_SANITIZE=ON` (ASan) conflicts with Antithesis's deterministic/coverage runtime instrumentation in Ubuntu 24.04 containers (unverified without `snouty`).
