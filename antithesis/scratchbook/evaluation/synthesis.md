---
sut_path: .
commit: 441e26c897f071b102ad4a57a99a4cf033608251
updated: 2026-12-03
external_references:
  - path: doc/opendht-core-protocol.md
    why: User-authorized supplemental OpenDHT core protocol RFC draft ("The directory and Gemini's own rfc draft") consulted for candidate protocol behaviors, timers, and state-machine edge cases, independently verified against local source and tests.
---

# Property Evaluation Synthesis

## Evidence Inputs

- `antithesis/scratchbook/evaluation/antithesis-fit.md` (Lens 1: Antithesis Fit)
- `antithesis/scratchbook/evaluation/coverage-balance.md` (Lens 2: Coverage Balance)
- `antithesis/scratchbook/evaluation/implementability.md` (Lens 3: Implementability)
- `antithesis/scratchbook/evaluation/wildcard.md` (Lens 4: Wildcard)

---

## Categorized Findings & Actions

### 1. Gaps (Targeted Discovery -> Expand Catalog from 24 to 26 Properties)

| ID | Source Lens(es) | Missing Risk / Failure Class | Action Taken |
| --- | --- | --- | --- |
| **G1** | Coverage Balance (#1) | **`Where` / `Select` Query Predicates & Multi-Query Multiplexing**: Zero properties covered server/client `Where` predicates, `Select` field projections (`Select::isSatisfiedBy` bug at `src/value.cpp:579` returning `false` against empty `SELECT *`), or `SearchCache` / `SearchNode` concurrent query multiplexing (`canGet` vs. `isDone` `Sp<Query>` pointer mismatch at `src/search.h:197-203, 255-258`). | Added `P1` property `where-select-query-and-multiplex-isolation` (`properties/where-select-query-and-multiplex-isolation.md`), integrated into `property-catalog.md` and Cluster 2/3 of `property-relationships.md`. |
| **G2** | Wildcard (#1), Coverage Balance (#3) | **`DhtRunner` Callback Re-Entrancy (`dht_mtx`) & `ExecutionContext` Teardown Safety**: `DhtRunner::dht_thread` holds non-recursive `dht_mtx` throughout `loop_()` (`src/dhtrunner.cpp:217-218`), so calling any of ~35 `dht_mtx`-locking getters inside a user callback self-deadlocks `dht_thread`; meanwhile `ExecutionContext::SharedState` (`include/opendht/thread_pool.h:122-160`, backing `DhtRunner` async DNS and `DhtProxyServer`/`DhtProxyClient` `Stoppable` teardown) had no dedicated property and overloaded `proxy-session-parity-and-thread-safety`. | Added `P1` property `runner-callback-reentrancy-and-execution-context-safety` (`properties/runner-callback-reentrancy-and-execution-context-safety.md`), integrated into `property-catalog.md` and Cluster 6 of `property-relationships.md`, decoupling teardown concurrency from `proxy-session-parity-and-thread-safety`. |

*Re-evaluation check*: Adding 2 targeted properties within existing categories (`Data Integrity`/`Protocol Contracts` and `Concurrency`/`Lifecycle Transitions`) does not create a new domain requiring a second full 4-lens pass.

---

### 2. Refinements (Direct Improvements to Existing Artifacts)

| ID | Source Lens(es) | Affected Artifact(s) | Refinement Applied |
| --- | --- | --- | --- |
| **R1** | Antithesis Fit (#1), Coverage Balance (#2, #4) | `permanent-put-survives-expiry-and-churn` | Scoped `Always` postcondition to post-quiescence with either a live permanent writer OR `>= 1` surviving storage replica; expanded `Test Sketch` to co-locate a longer-lived sibling value `vid_2` + listener on key `K` to trigger `Dht::storageRefresh` false-`200` / phantom `tellListenerRefreshed` (`src/dht.cpp:2863-2893`); added `Reachable` gate on `Refresh -> 404 -> AnnounceValue` fallback. |
| **R2** | Antithesis Fit (#1), Coverage Balance (#4) | `pht-split-and-lookup-completeness` | Gated `Always` lookup completeness on post-split convergence quiescence with live `Pht` writer instances, and added a `Reachable` gate on `Pht::split` leaf bifurcation. |
| **R3** | Antithesis Fit (#2) | `single-stack-listen-token-valid-and-cancellable`, `bootstrap-ping-reply-source-binding` | Reframed `single-stack-listen-token-valid-and-cancellable` around concurrent `listen`/`cancelListen` races across `pending_ops` drain and asymmetric IPv4/IPv6 partitions (noting `bind6`-only `token == 0` as an immediate deterministic bug); clarified `bootstrap-ping-reply-source-binding` as a passive SUT check pending maintainer confirmation. |
| **R4** | Antithesis Fit (#3) | `persisted-state-survives-restart`, `socket-error-rebind-no-deadlock` | Promoted `persisted-state-survives-restart` from `P2` to `P1`; added a `Reachable` gate and explicit local-socket/interface error trigger requirement to `socket-error-rebind-no-deadlock`. |
| **R5** | Implementability (#1), Wildcard (#2) | `listen-eventual-delivery-and-cancel-cleanup` | Corrected remote `Storage::listeners` expiration from assumed `30s` to verified `Node::NODE_EXPIRE_TIME = 10m` (`src/storage.h:304`, `660s` total after `cancelListen`), scoping short-run cancel checks to local `OpCache` (`> 60s`) and SUT-side checks to `Storage::listeners`; explicitly added `> 650ms` container-pause (`RX_QUEUE_MAX_DELAY`) and asymmetric-drop scenarios to exercise the `sendUpdateValues` no-op `on_expired` + `storageAddListener` missed-resync blackhole (`src/dht.cpp:1502-1519`). |
| **R6** | Implementability (#1, #2, #3), Wildcard (#2) | `storage-maintenance-no-unreplicated-loss`, `acked-put-retrievable`, `no-orphaned-pending-request-after-error-reply`, `sut-analysis.md` | Specified `< 2s` graceful `shutdown(cb, false)` trigger on an in-process/diagnostic storage `DhtRunner` for `storage-maintenance-no-unreplicated-loss`; added 4 ephemeral non-client `DhtRunner`s in `acked-put-retrievable` to reach `TARGET_NODES = 8` and corrected `Storage::MAX_VALUES = 65536` (`src/storage.h:97`) in `acked-put-retrievable` and `sut-analysis.md`; added static-IP container-restart + `15s` `ValueType` shortcut to trigger `Refresh -> Error 401` within ~5–10s in `no-orphaned-pending-request-after-error-reply`. |
| **R7** | Coverage Balance (#4) | `storage-accounting-and-quota-bounds`, `fragmented-payload-integrity-and-bounded-buffers` | Added `Reachable` gates on `Dht::expireStore()` remote quota eviction and out-of-order early `"y":"p"` fragment buffering. |
| **R8** | Coverage Balance (#3), Implementability (#4), Wildcard (#1) | `proxy-session-parity-and-thread-safety`, `deployment-topology.md` | Promoted `proxy-session-parity-and-thread-safety` from `P2` to `P1` (focused on REST/SSE/push/wall-clock parity after moving `ExecutionContext` teardown to G2); updated `deployment-topology.md` SDK notes (`Pht`/`Where`/`Select` are in Python Cython, while quotas, `pushNotificationReceived`, and `exportValues`/`importValues` require C++, plus callback `dht_mtx` non-reentrancy rule). |

---

### 3. Biases (Escalated for Human Judgment)

1. **B1 — Flat Routable Overlay vs. NAT-Masqueraded / Address-Roaming Edge Topology** (`wildcard.md` Finding 3):
   - **Evidence**: All 6 containers in `deployment-topology.md` use direct routable bridge IPs without NAT port translation, leaving `Dht::reportedAddr` quorum voting and `publicAddressChangedCb` (`src/dht.cpp:1639-1688`) unexercised.
   - **Judgment call needed**: Should the topology remain minimal (6 containers, optimizing state-space speed for core Kademlia/cache/crypto/proxy bugs) or add a NAT-masquerading router container to test dynamic source-port rewriting and address-roaming clients?
2. **B2 — WAN Kademlia & Core Proxy Focus vs. LAN Multicast (`PeerDiscovery`) & Proxy TLS** (`coverage-balance.md` Finding 3 / Uncertainties):
   - **Evidence**: Zero properties target `src/peer_discovery.cpp` (UDP multicast LAN peer discovery) or `DhtProxyServer` TLS certificate rotation (`--proxyserverssl`).
   - **Judgment call needed**: Confirm whether LAN multicast discovery or proxy TLS termination is a priority deployment mode warranting dedicated properties and container setup.
