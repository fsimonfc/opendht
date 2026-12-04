---
sut_path: .
commit: 441e26c897f071b102ad4a57a99a4cf033608251
updated: 2026-12-03
external_references:
  - path: doc/opendht-core-protocol.md
    why: User-authorized supplemental OpenDHT core protocol RFC draft ("The directory and Gemini's own rfc draft") consulted for candidate protocol behaviors, timers, and state-machine edge cases, independently verified against local source and tests.
---

# Evaluation Lens 1: Antithesis Fit

## Detailed Analysis

### 1. Unit-Test Territory vs. State-Space Exploration

- **`bootstrap-ping-reply-source-binding` (`P2`, Protocol Contracts)**
  Ordinary replies to anonymous bootstrap pings and admission of multipart replies use different endpoint checks (`src/network_engine.cpp:49-61,649-664`). Passive instrumentation can measure how often an honest multihomed responder uses a different source endpoint. First clarify whether accepting that behavior is intentional; if not, keep the endpoint invariant as a passive SUT assertion.
- **`single-stack-listen-token-valid-and-cancellable` (`P1`, Lifecycle Transitions)**
  `DhtRunner::listen` (`src/dhtrunner.cpp:693-702`) deterministically returns `std::future<size_t>` resolving to `0` on the very first call when `dht_` (IPv4) is `nullptr` (`bind6`-only). That static defect requires zero fault injection or concurrency. What *does* belong in Antithesis's sweet spot is the **concurrent `listen` -> `cancelListen` lifecycle race** across `pending_ops_prio` / `pending_ops` queue drain (`src/dhtrunner.cpp:685-734`) combined with **asymmetric IPv4-vs-IPv6 network partitions** on dual-stack nodes.

### 2. Assertion-Type & Fault-Model Precondition Mismatches

- **`permanent-put-survives-expiry-and-churn` (`P0`, Data Integrity)**
  The catalog specifies `Always + Sometimes` with the condition *"provided at least one storage node remains reachable per step."* In `deployment-topology.md`, Antithesis container restarts/kills and partitions are enabled. If Antithesis simultaneously restarts/isolates the permanent writer *and* the subset of nodes currently storing `(K, vid)` (leaving other storage nodes reachable that never received `(K, vid)`), an unconditional `Always` check will fire a false positive! Unlike `acked-put-retrievable` (which carefully scopes its `Always` postcondition to healed partitions and `>= 1` un-restarted replica from the storage set, or an active un-killed permanent writer after `PutRefresh` interval), `permanent-put-survives-expiry-and-churn` needs explicit fault-survival preconditions so Antithesis faults don't trivially falsify `Always`.
- **`pht-split-and-lookup-completeness` (`P2`, Distributed Coordination)**
  The catalog specifies `Always` that every acknowledged `Pht::insert` is returned by subsequent `Pht::lookup` *"across concurrent leaf splits (`MAX_NODE_ENTRY_COUNT = 16`)."* As `properties/pht-split-and-lookup-completeness.md` documents (`src/indexation/pht.cpp:508-551`), `Pht::split` writes `-1` split canaries to parent leaf `P` **before** prior writers asynchronously receive their `listen` notifications and re-insert entries into child leaves `P0`/`P1`. Checking `Always` *mid-split* (before listener delivery + child `put` convergence, or when prior `Pht` client objects have been destroyed) conflates unavoidable asynchronous split propagation with permanent index loss. The `Always` check must be gated on **post-quiescence with live `Pht` writer instances** (or framed to specifically test whether post-quiescence lookup recovers all live writers' entries and expose offline-writer loss separately).

### 3. Underestimated & Fault-Mechanism-Dependent Properties

- **Underestimated Antithesis Value — `persisted-state-survives-restart` (`P2` -> should be `P1`)**:
  OpenDHT's CppUnit suite has **zero** crash/restart persistence tests (`existing-assertions.md`), while `deployment-topology.md` explicitly enables `persist_path` on `dht-bootstrap` and `dht-node-2` with container restarts! Antithesis container-kill fault injection mid-`saveState` (`std::ofstream` truncation at `src/dht.cpp:2921`), combined with `importValues` permanent-TTL demotion (`src/dht.cpp:2466`) and post-restart `secret` rotation (`token-rotation-recovery-reached`), is prime Antithesis territory and deserves `P1` priority alongside `token-rotation-recovery-reached`.
- **Fault-Mechanism Mismatch Risk — `socket-error-rebind-no-deadlock` (`P2`)**:
  Antithesis network fault injection typically drops, delays, or partitions packets in the virtual network rather than making a bound local UDP socket return `EPIPE`/`ENETDOWN` from `sendto`/`recvfrom` (`UdpSocket::onReceived` -> `onSocketError` at `src/dhtrunner.cpp:176`). Relying solely on Antithesis network faults to trigger `onSocketError` means the `rx_mtx` self-deadlock path will likely never be reached (`Reachable` would fail!) unless the workload or test command explicitly triggers local interface/address state changes or `connectivityChanged()` alongside active socket errors.

---

## Structured Summary

### Findings

1. **Properties**: `permanent-put-survives-expiry-and-churn`, `pht-split-and-lookup-completeness`
   - **Scope**: Property-specific
   - **Concern**: `Always` postconditions lack explicit fault-quiescence / live-replica / live-writer preconditions, risking false-positive `Always` failures under normal Antithesis container-kill and async split-migration delays.
   - **Evidence**: `permanent-put-survives-expiry-and-churn` requires only *"at least one storage node remains reachable"*, which fails if the writer and original storage set restart while an empty node stays up; `Pht::split` (`src/indexation/pht.cpp:508-551`) relies on asynchronous listener callbacks from live `Pht` writers.
   - **Suggested action**: Tighten `Always` preconditions in both properties to require post-fault quiescence and continuity of either the permanent writer or `>= 1` replica holding `(K, vid)` (for permanent put), and post-split convergence quiescence (for PHT).

2. **Properties**: `single-stack-listen-token-valid-and-cancellable`, `bootstrap-ping-reply-source-binding`
   - **Scope**: Property-specific
   - **Concern**: Portions of both properties (`bind6`-only returning token `0` at `src/dhtrunner.cpp:693`, and missing `SockAddr` verification on `Ping` reply at `src/network_engine.cpp:427`) are 100% deterministic unit-test bugs rather than non-deterministic state-space exploration targets.
   - **Evidence**: Neither defect depends on scheduling, packet loss, or fault interleaving.
   - **Suggested action**: Reframe `single-stack-listen-token-valid-and-cancellable` around concurrent `listen`/`cancelListen` races across `pending_ops` drain and asymmetric IPv4/IPv6 partitions (noting `bind6`-only `token == 0` as an immediate deterministic failure case). Keep `bootstrap-ping-reply-source-binding` as a passive SUT check pending maintainer confirmation.

3. **Properties**: `persisted-state-survives-restart`, `socket-error-rebind-no-deadlock`
   - **Scope**: Property-specific
   - **Concern**: `persisted-state-survives-restart` underestimates Antithesis's crash/restart value at `P2`, whereas `socket-error-rebind-no-deadlock` assumes Antithesis network faults will trigger local kernel UDP socket error callbacks (`onSocketError`), which virtual packet drops usually do not.
   - **Evidence**: `src/dht.cpp:2921` (`saveState` in-place write) + `src/dht.cpp:2466` (`importValues` permanent demotion) are directly exercised by container kill/restart on `dht-bootstrap` and `dht-node-2`; `src/dhtrunner.cpp:176-184` (`onSocketError`) only runs when `sendto`/`recvfrom` returns a local socket error code.
   - **Suggested action**: Promote `persisted-state-survives-restart` to `P1`; add a `Reachable` gate and explicit local-interface/fault trigger note on `socket-error-rebind-no-deadlock` so an unreached `onSocketError` path is immediately visible.

### Passes

- Core `P0` properties (`acked-put-retrievable`, `signed-edit-monotonicity`, `listener-no-premature-expire-with-live-replicas`, `listen-eventual-delivery-and-cancel-cleanup`) sit squarely in Antithesis's sweet spot (multi-node packet reordering, clock jitter, partial partition, and multi-tier cache refcount interleavings).
- `token-rotation-recovery-reached` (`Reachable` + `Sometimes`) and `no-orphaned-pending-request-after-error-reply` (`Always`) directly leverage container restarts and error interleavings that existing CppUnit suites never exercise.

### Uncertainties

- Whether Antithesis's network fault injector ever injects local kernel socket errors (`ENETUNREACH`/`EPIPE`/`EADDRNOTAVAIL`) on container UDP sockets vs. purely dropping/delaying packets between virtual interfaces (unverified without `snouty`/platform docs).
