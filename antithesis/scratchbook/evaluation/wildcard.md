---
sut_path: .
commit: 441e26c897f071b102ad4a57a99a4cf033608251
updated: 2026-12-03
external_references:
  - path: doc/opendht-core-protocol.md
    why: User-authorized supplemental OpenDHT core protocol RFC draft ("The directory and Gemini's own rfc draft") consulted for candidate protocol behaviors, timers, and state-machine edge cases, independently verified against local source and tests.
---

# Evaluation Lens 4: Wildcard

## Context Received From Lenses 1–3

- **Lens 1 (Antithesis Fit)**: Evaluated whether properties require non-deterministic state-space/fault exploration vs. deterministic unit tests, and audited `Always` preconditions under faults.
- **Lens 2 (Coverage Balance)**: Audited portfolio coverage against `sut-analysis.md` (`Where`/`Select` queries, multi-value `Refresh` false-200, `dht-proxy` concentration, `PeerDiscovery`, and `Reachable` coverage).
- **Lens 3 (Implementability)**: Audited cross-container observability, `TARGET_NODES = 8` vs. 5-container sizing, long hardcoded timers (`10m`–`45m`), and Python Cython vs. C++ API gaps.

---

## Detailed Analysis

### 1. Questioning the Framing: "`DhtRunner` Is Thread-Safe" & Passive Callbacks (`src/dhtrunner.cpp:217-218`)

Both `sut-analysis.md` and the 24-property catalog assumed workload callers invoke `DhtRunner` methods from external threads while callbacks passively record observations. Real OpenDHT applications (and naive Antithesis assertion hooks!) routinely inspect node state or chain operations **from inside `get`, `listen`, `put`, `statusChangedCallback`, `publicAddressChangedCb`, or `shutdownCallbacks_`**.

Inspecting `src/dhtrunner.cpp:216-218` and `include/opendht/dhtrunner.h:473` reveals a major architectural trap:
- `dht_mtx` is a **non-recursive `mutable std::mutex`**.
- `dht_thread` acquires `std::unique_lock lk(dht_mtx)` for the **entire duration of `loop_()`** — including every inline user callback!
- While `get`, `put`, `listen`, `cancelListen`, and `bootstrap` lock `storage_mtx` (safe to enqueue asynchronously from callbacks **unless** the caller blocks on the returned `std::future::get()`, which deadlocks `dht_thread` waiting for itself!), **~35 synchronous `DhtRunner` methods lock `dht_mtx` directly** (`getNodeInfo`, `getNodesStats`, `getStoreSize`, `getBound`, `getBoundPort`, `exportNodes`, `exportValues`, `findCertificate`, `registerCertificate`, `registerType`, `setLoggers`, `publicAddresses`, `join`, etc.).
- Calling **any** of those methods inside a `DhtRunner` callback causes an **instant `dht_thread` self-deadlock**! This simultaneously exposes a missing concurrency/API-contract **Gap** and a critical **Implementability** hazard for Antithesis harness authors.

### 2. Cross-Cutting Protocol + Pause Fault Blind Spot: Permanent `Listen` Blackhole on Surviving `socket_id` & `10-Minute` Remote Listener Retention (`src/dht.cpp:1502-1519`, `src/storage.h:304`, `src/dhtrunner.cpp:741-756`)

Combining CPU-stall behavior (`RX_QUEUE_MAX_DELAY = 650ms`, `src/dhtrunner.cpp:741-756`), `sendUpdateValues` error handling (`src/network_engine.cpp:1556`), and `Storage::expire` (`src/storage.h:304`) uncovers two critical facts missed by earlier passes:

1. **Correction to Lens 3 & `listen-eventual-delivery-and-cancel-cleanup`**:
   `Storage::expire` (`src/storage.h:304`) expires remote listeners via `l->second.time + Node::NODE_EXPIRE_TIME < now` (**`10 minutes`**, NOT `LISTEN_EXPIRE_TIME = 30s`!). Thus, after `cancelListen`, remote `Storage::listeners` entries persist for **`OP_MARGIN (60s) + NODE_EXPIRE_TIME (600s) = 660 seconds`** (`11 minutes`), meaning a 95-second remote-cleanup assertion in Lens 3 would deterministically fail!
2. **Permanent Missed Notification After Transient Drop / `650ms` Stall**:
   When storage node `N` sends `UpdateValue(V_new)` to subscriber `S` (`socket_id = sid`), `sendUpdateValues` sets a **no-op `on_expired` callback** (`src/network_engine.cpp:1556`). If `UpdateValue` fails its 3 retries (e.g., during a ~22s asymmetric `N -> S` packet drop or repeated `> 650ms` CPU pauses on `S` where `DhtRunner::loop_()` silently discards `rcv` packets older than `RX_QUEUE_MAX_DELAY`), `st.listeners[S][sid]` remains in `N`'s `Storage::listeners` (for 10 minutes!). When `S`'s periodic `Listen(K, sid)` refresh subsequently reaches `N`, `Dht::storageAddListener` (`src/dht.cpp:1502-1519`) finds `l != node_listeners.end()` and **only updates `l->second.refresh(...)` without re-sending stored values**, while `Dht::onListenDone` (`src/dht.cpp:2746`) skips `searchSendGetValues` because `sr->done` is already `true`! `S` permanently misses `V_new` even after all faults stop!
3. **Minor Constant Verification Fix**: `Storage::MAX_VALUES` in `src/storage.h:97` is `64 * 1024` (`65536`), not `2048` as noted in `sut-analysis.md` Sections 4/7 and `acked-put-retrievable`.

### 3. Missing Operational Perspective: Flat Routable Container Bridge vs. NAT / Address-Roam Reality

OpenDHT is built for edge/mobile P2P peers behind NATs (`reported_addr` quorum voting in `Dht::reportedAddr`, `publicAddressChangedCb` at `src/dht.cpp:1639-1688`, symmetric port mapping breaking `makeToken(addr)`). In `deployment-topology.md`, all 6 containers sit on a flat routable Docker bridge with static IPs and zero NAT masquerading, so `reportedAddr` quorum shifts and NAT port rewrites never happen unless either simulated or prioritized. Whether the verification campaign should optimize for server/overlay DHT correctness vs. NAT-roaming/mobile-proxy edge clients is a strategic **Bias** requiring human judgment.

---

## Structured Summary

### Findings

1. **Properties**: Catalog-wide (missing callback re-entrancy / `dht_mtx` contract & harness deadlock trap)
   - **Scope**: Catalog-wide
   - **Concern**: `DhtRunner::dht_thread` holds non-recursive `dht_mtx` across all inline user callbacks (`src/dhtrunner.cpp:217-218`), so calling any `dht_mtx`-locking `DhtRunner` method (`getNodeInfo`, `getStoreSize`, `exportValues`, `findCertificate`, etc.) or `.get()` on a `DhtRunner` future inside a callback deadlocks `dht_thread` — both a real library concurrency hazard and a trap for Antithesis workload assertions.
   - **Evidence**: `include/opendht/dhtrunner.h:473` (`mutable std::mutex dht_mtx`), `src/dhtrunner.cpp:217-218`, and 35 `std::lock_guard lck(dht_mtx)` sites in `src/dhtrunner.cpp`.
   - **Suggested action**: Add/integrate a callback re-entrancy & non-blocking `loop_()` liveness property (exercising safe async `get`/`put`/`listen`/`cancelListen` chaining from callbacks while forbidding or guarding `dht_mtx` self-locks in workload assertion callbacks).

2. **Properties**: `listen-eventual-delivery-and-cancel-cleanup` (plus `sut-analysis.md` / `acked-put-retrievable` constant note)
   - **Scope**: Property-specific (cross-cutting `RX_QUEUE_MAX_DELAY` + `UpdateValue` expiry + `Storage::listeners` TTL)
   - **Concern**: Remote `Storage::listeners` uses `NODE_EXPIRE_TIME = 10m` (`src/storage.h:304`), not `30s` (`LISTEN_EXPIRE_TIME`), invalidating `< 11m` remote-listener-expiry checks in short runs; simultaneously, `sendUpdateValues` no-op `on_expired` (`src/network_engine.cpp:1556`) + `storageAddListener` skipping value resync on existing `socket_id` (`src/dht.cpp:1518-1519`) causes permanent missed updates after `> 650ms` CPU pauses or ~22s asymmetric drops. Also `Storage::MAX_VALUES` is `65536` (`src/storage.h:97`), not `2048`.
   - **Evidence**: `src/storage.h:97, 304`, `src/dht.cpp:1502-1519, 2746`, `src/network_engine.cpp:1556`, `src/dhtrunner.cpp:741-756`.
   - **Suggested action**: Refine `listen-eventual-delivery-and-cancel-cleanup` (check local `OpCache` teardown after `OP_MARGIN = 60s` rather than `11m` remote `Storage::listeners` in short timelines, and explicitly include `> 650ms` container-pause / asymmetric-drop scenarios in its test sketch), and fix `Storage::MAX_VALUES = 65536` in `sut-analysis.md` and `acked-put-retrievable`.

3. **Properties**: Catalog-wide (deployment & product-risk orientation)
   - **Scope**: Catalog-wide
   - **Concern**: The catalog and flat Docker bridge topology heavily emphasize server-style direct-UDP Kademlia invariants (22/24 properties) with static routable IPs, leaving NAT address-roaming (`reportedAddr` quorum / `publicAddressChangedCb`), LAN multicast `PeerDiscovery`, and mobile proxy-client dominance under-weighted if the primary target consumer is mobile/NATted edge devices (e.g., Jami).
   - **Evidence**: `src/dht.cpp:1639-1688` (`reportedAddr`), `src/peer_discovery.cpp`, `deployment-topology.md`.
   - **Suggested action**: Escalate as a portfolio **Bias** for human judgment (flat overlay vs. NAT-masqueraded / proxy-heavy client focus).

### Passes

- Questioning the `Node::getNewTid()` assumption confirmed `Node` seeds `transaction_id` from `crypto::random_device` (`include/opendht/network_engine.h:290`), ruling out cross-restart deterministic `tid == 1` collisions.

### Uncertainties

- Whether Antithesis process-pause / CPU-throttling faults advance `std::chrono::steady_clock::now()` by `> 650ms` between `UdpSocket::rcv_thread` enqueuing `pkt.received` and `DhtRunner::loop_()` popping `rcv` (likely yes under virtualized scheduling delays, unverified without running in Antithesis).
