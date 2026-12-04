---
sut_path: .
commit: 441e26c897f071b102ad4a57a99a4cf033608251
updated: 2026-12-03
external_references:
  - path: doc/opendht-core-protocol.md
    why: User-authorized supplemental OpenDHT core protocol RFC draft ("The directory and Gemini's own rfc draft") consulted for candidate protocol behaviors, timers, and state-machine edge cases, independently verified against local source and tests.
---

# Evaluation Lens 2: Coverage Balance

## Detailed Analysis

### 1. SUT Risk Areas With Zero or Missing Properties (Gaps)

1. **`Where` / `Select` Query Predicates & Multi-Query Multiplexing (`src/value.cpp`, `src/search.h`, `src/op_cache.h`, `src/dht.cpp`)**
   - OpenDHT implements an expressive query language (`Where` filtering by `id`, `ValueType`, `seq`, `owner`, `recipient`, `user_type`; `Select` field projections) and multiplexes multiple local `get`/`listen` queries for the same `InfoHash` inside `Search::listeners` / `SearchNode::listenStatus` (`std::map<Query, NodeInsertionStatus>`) and `SearchCache::ops` (`src/op_cache.h:125-210`).
   - **Zero** of the 24 cataloged properties verify `Where`/`Select` query completeness, field-projection fidelity, or isolation when two concurrent `get`/`listen` calls on the same node and `InfoHash` use different `Where`/`Select` clauses (or cancel one query while keeping the sibling query active).

2. **Multi-Value / Coexisting-Listener `Refresh` False-200 Bug (`sut-analysis.md` Section 4 Row 2, `src/dht.cpp:2863-2893`)**
   - `sut-analysis.md` Section 4 explicitly identified that `Dht::storageRefresh(id, vid)` returns `true` (sending a `200` `Reply` instead of `404 NOT_FOUND`) whenever `store.find(id) != store.end()`, even when `s->second.refresh(now, vid)` returned `{nullptr, min}` because `vid` expired during a partition while a *second* value `vid_2` or a remote `Listener` kept `store[id]` allocated! Even worse, `storageRefresh` broadcasts `tellListenerRefreshed(..., {vid})` *before* checking whether `vid` still exists (`src/dht.cpp:2870-2884`).
   - While `permanent-put-survives-expiry-and-churn` tests permanent put survival in general, its `Test Sketch` puts `(K, V)` on an otherwise idle key `K` — missing the cross-cutting **multi-value / coexisting-listener key state** required to trigger `store.find(K) != store.end()` after `vid` expires!

3. **Optional `PeerDiscovery` Multicast Subsystem & `ExecutionContext` Lifecycle (`sut-analysis.md` Section 4 Row 6 & Section 5, `src/peer_discovery.cpp`, `include/opendht/thread_pool.h:122-160`)**
   - `sut-analysis.md` flagged three concurrency defects in `ExecutionContext::SharedState` (`destroy(wait=false)` race allowing `pendingTasks` to run after `stop()`, `ongoingTasks` leak on early `destroyed` return, and unguarded exception hang in `~ExecutionContext()`), which underpins `DhtRunner` async DNS bootstrap and `DhtProxyServer`. Neither `ExecutionContext` stop/teardown races nor optional LAN multicast `PeerDiscovery` (`OPENDHT_PEER_DISCOVERY=ON` in `docker/DockerfileNoble`) has coverage. (`PeerDiscovery` absence may be an intentional scope tradeoff for WAN Kademlia, i.e., a potential portfolio bias, whereas `ExecutionContext` teardown directly affects `dht-proxy` and `DhtRunner`.)

### 2. Portfolio Skew Across Components (`dht-proxy` Under-Investment)

- In `deployment-topology.md`, `dht-proxy` (`DhtProxyServer` + `DhtProxyClient` + `http::Connection` + push notifications) is 1 of the 5 SUT containers, accounts for ~3,300 LOC across `src/dht_proxy_server.cpp`, `src/dht_proxy_client.cpp`, and `src/http.cpp`, and is one of the **top 3 git bug-fix churn hotspots** in `sut-analysis.md` Section 9.
- Yet 22 of 24 properties target direct UDP `Dht`/`NetworkEngine`, while **all** proxy/REST/streaming/push/timer/concurrency behavior is bundled into a **single overloaded `P2` property** (`proxy-session-parity-and-thread-safety`). If that single composite property fails, triage blurs REST `put`/`cancelPut` parity, HTTP streaming listener reconnects, push-notification `OpValueCache` ordering under wall-clock skew, and `Stoppable` session teardown races. Splitting or elevating proxy push/listen convergence vs. proxy lifecycle/cancel safety improves diagnostic precision and matches git risk.

### 3. Assertion-Type Portfolio Imbalance (Missing `Reachable` Path Gates)

- Current assertion-type counts across the 24 properties:
  - `Always` / `AlwaysOrUnreachable`: 20 properties
  - `Sometimes`: 8 properties
  - `Unreachable`: 3 properties
  - `Reachable`: **1 property** (`token-rotation-recovery-reached`)
- Relying on `Always` without paired `Reachable` gates on rare protocol branches means Antithesis could trivially satisfy `Always` assertions without ever exercising:
  1. `Dht::expireStore()` remote quota eviction (`storage-accounting-and-quota-bounds`),
  2. `Refresh -> Error 404 -> full AnnounceValue` recovery (`permanent-put-survives-expiry-and-churn`),
  3. Multi-packet `"y":"p"` out-of-order early-fragment buffering (`fragmented-payload-integrity-and-bounded-buffers`),
  4. `Pht::split` leaf bifurcation (`pht-split-and-lookup-completeness`).

---

## Structured Summary

### Findings

1. **Properties**: Catalog-wide (missing query/multiplexing coverage)
   - **Scope**: Catalog-wide
   - **Concern**: Zero properties test OpenDHT's `Where` / `Select` query subsystem or `SearchCache` / `SearchNode::listenStatus` multiplexing when multiple `get`/`listen` queries with distinct `Where`/`Select` clauses share the same `InfoHash` on a node.
   - **Evidence**: `src/value.cpp` (`Where`/`Select`), `src/search.h` (`std::map<Query, NodeInsertionStatus>`), and `src/op_cache.h` (`SearchCache::ops`) form a major cross-cutting read/cache subsystem completely unrepresented in `property-catalog.md`.
   - **Suggested action**: Add a dedicated property covering `Where`/`Select` query accuracy, multi-query listener multiplexing, and per-query cancellation isolation on shared `InfoHash`es.

2. **Properties**: `permanent-put-survives-expiry-and-churn` (and `sut-analysis.md` Section 4 Row 2)
   - **Scope**: Property-specific (cross-cutting storage + refresh + listener interaction)
   - **Concern**: `sut-analysis.md` Section 4 Row 2 documented a severe silent-loss bug in `Dht::storageRefresh` (`src/dht.cpp:2863-2893`) when `vid_1` expires during a partition while a sibling `vid_2` or listener keeps `store[K]` alive (`onRefresh` returns `200 OK` and sends phantom `tellListenerRefreshed` for missing `vid_1`), yet `permanent-put-survives-expiry-and-churn`'s test sketch uses an isolated single-value key and never triggers this branch.
   - **Evidence**: `src/dht.cpp:2863-2893` returns `true` whenever `store.find(id) != store.end()`, regardless of `s->second.refresh(...)` returning `{nullptr, min}`.
   - **Suggested action**: Expand `permanent-put-survives-expiry-and-churn` (or add a targeted multi-value refresh property) so permanent puts share keys with longer-lived values and active listeners across partition/expiry windows, plus add a `Reachable` marker on `Refresh -> 404 -> AnnounceValue` fallback.

3. **Properties**: `proxy-session-parity-and-thread-safety` (and catalog-wide component balance)
   - **Scope**: Catalog-wide
   - **Concern**: `DhtProxyServer` / `DhtProxyClient` / `http` + `ExecutionContext` represent ~3,300 LOC, 1 of 5 SUT containers, and a top-3 git bug-fix hotspot, but are compressed into a single `P2` catch-all property, while optional `PeerDiscovery` has 0 properties.
   - **Evidence**: `sut-analysis.md` Sections 4, 5, 6, and 9; `deployment-topology.md` (`dht-proxy`).
   - **Suggested action**: Split `proxy-session-parity-and-thread-safety` into (a) `P1` functional/clock-skew parity for proxy REST puts, streaming listeners, and push notifications, and (b) `P2` concurrent session/client teardown & `ExecutionContext::stop()` safety; record `PeerDiscovery` exclusion as an explicit scope/bias decision for the user.

4. **Properties**: Catalog-wide (`Reachable` coverage)
   - **Scope**: Catalog-wide
   - **Concern**: Only 1 of 24 properties uses `Reachable`, leaving critical rare branches (`expireStore` eviction, `Refresh -> 404` fallback, early `"y":"p"` fragment buffering, `Pht::split`) without coverage-guidance markers.
   - **Evidence**: `property-catalog.md` assertion-type inventory (20 `Always`, 8 `Sometimes`, 3 `Unreachable`, 1 `Reachable`).
   - **Suggested action**: Pair `Reachable` preconditions/branch markers with `storage-accounting-and-quota-bounds`, `permanent-put-survives-expiry-and-churn`, `fragmented-payload-integrity-and-bounded-buffers`, and `pht-split-and-lookup-completeness`.

### Passes

- Core Kademlia data integrity, listener cache refcounting (`OpValueCache` -> `SearchCache` -> `ValueCache`), GnuTLS `SecureDht` signing/encryption, dual-stack bootstrap, and error-handling paths are thoroughly covered and grounded in exact C++ line evidence.
- Safety (`Always`/`Unreachable`) and liveness (`Sometimes`) are both well represented across `P0` and `P1`.

### Uncertainties

- Whether OpenDHT consumers in the target deployment rely on LAN multicast `PeerDiscovery` (`src/peer_discovery.cpp`) or `DhtProxyServer` TLS mode (`--proxyserverssl`) enough to justify dedicated container/cert setup.
