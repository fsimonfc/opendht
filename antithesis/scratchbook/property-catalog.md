---
sut_path: .
commit: 441e26c897f071b102ad4a57a99a4cf033608251
updated: 2026-12-03
external_references:
  - path: doc/opendht-core-protocol.md
    why: User-authorized supplemental OpenDHT core protocol RFC draft ("The directory and Gemini's own rfc draft") consulted for candidate protocol behaviors, timers, and state-machine edge cases, independently verified against local source and tests.
---

# OpenDHT Property Catalog

## Overview

This catalog defines **26 specific, checkable Antithesis properties** for OpenDHT (`libopendht` / `dhtnode` / `DhtProxyServer` / `DhtProxyClient` / `indexation::Pht`), synthesized from all 11 sequential discovery focuses (`Data Integrity`, `Concurrency`, `Failure Recovery`, `Protocol Contracts`, `Resource Boundaries`, `Security Boundaries`, `Distributed Coordination`, `Lifecycle Transitions`, `Idempotency and Replay`, `Version Compatibility`, and `Wildcard`) and refined through the 4-lens portfolio evaluation (`evaluation/synthesis.md`).

Every property maps 1:1 to a source-backed evidence file in `antithesis/scratchbook/properties/{slug}.md` and cross-references `existing-assertions.md` (which confirmed zero pre-existing Antithesis SDK assertions in the repository).

### Focus Coverage Summary

- **Focus 1 (Data Integrity):** `acked-put-retrievable`, `permanent-put-survives-expiry-and-churn`, `storage-accounting-and-quota-bounds`, `signed-edit-monotonicity`, `listener-no-premature-expire-with-live-replicas`, `where-select-query-and-multiplex-isolation`, `fragmented-payload-integrity-and-bounded-buffers`, `pht-split-and-lookup-completeness`
- **Focus 2 (Concurrency):** `socket-error-rebind-no-deadlock`, `connecting-state-and-stall-progress`, `graceful-shutdown-drains-ops-cleanly`, `runner-callback-reentrancy-and-execution-context-safety`, `proxy-session-parity-and-thread-safety`
- **Focus 3 (Failure Recovery):** `permanent-put-survives-expiry-and-churn`, `storage-maintenance-no-unreplicated-loss`, `persisted-state-survives-restart`, `transient-error-no-permanent-peer-blackout`, `no-orphaned-pending-request-after-error-reply`, `token-rotation-recovery-reached`, `socket-error-rebind-no-deadlock`
- **Focus 4 (Protocol Contracts):** `acked-put-retrievable`, `permanent-put-survives-expiry-and-churn`, `get-callback-no-seq-regression`, `listen-eventual-delivery-and-cancel-cleanup`, `single-stack-listen-token-valid-and-cancellable`, `where-select-query-and-multiplex-isolation`, `routing-table-excludes-clients-and-wrong-network`, `bootstrap-ping-reply-source-binding`, `transient-error-no-permanent-peer-blackout`, `no-orphaned-pending-request-after-error-reply`, `token-rotation-recovery-reached`, `proxy-session-parity-and-thread-safety`
- **Focus 5 (Resource Boundaries):** `storage-accounting-and-quota-bounds`, `single-stack-listen-token-valid-and-cancellable`, `fragmented-payload-integrity-and-bounded-buffers`, `transient-error-no-permanent-peer-blackout`, `connecting-state-and-stall-progress`
- **Focus 6 (Security Boundaries):** `signed-edit-monotonicity`, `routing-table-excludes-clients-and-wrong-network`, `bootstrap-ping-reply-source-binding`, `unauthorized-mutation-rejected`, `encrypted-value-confidentiality-and-delivery`
- **Focus 7 (Distributed Coordination):** `acked-put-retrievable`, `permanent-put-survives-expiry-and-churn`, `storage-maintenance-no-unreplicated-loss`, `get-callback-no-seq-regression`, `listener-no-premature-expire-with-live-replicas`, `listen-eventual-delivery-and-cancel-cleanup`, `dual-stack-bootstrap-convergence`, `encrypted-value-confidentiality-and-delivery`, `pht-split-and-lookup-completeness`
- **Focus 8 (Lifecycle Transitions):** `persisted-state-survives-restart`, `listen-eventual-delivery-and-cancel-cleanup`, `single-stack-listen-token-valid-and-cancellable`, `dual-stack-bootstrap-convergence`, `socket-error-rebind-no-deadlock`, `connecting-state-and-stall-progress`, `graceful-shutdown-drains-ops-cleanly`, `runner-callback-reentrancy-and-execution-context-safety`
- **Focus 9 (Idempotency and Replay):** `signed-edit-monotonicity`, `get-callback-no-seq-regression`, `listener-no-premature-expire-with-live-replicas`, `fragmented-payload-integrity-and-bounded-buffers`
- **Focus 10 (Version Compatibility):** `persisted-state-survives-restart`, `routing-table-excludes-clients-and-wrong-network`, `proxy-session-parity-and-thread-safety`
- **Focus 11 (Wildcard & Portfolio Gap Discovery):** `where-select-query-and-multiplex-isolation`, `runner-callback-reentrancy-and-execution-context-safety`, `proxy-session-parity-and-thread-safety`, `pht-split-and-lookup-completeness`

---

## Catalog-Wide & Escalated Open Questions

- **Antithesis C++ vs. Python SDK Packaging (`(partial: Cython Python bindings and REST endpoints allow driver-side assertions immediately; exact C++ libantithesis header/CMake symbols in target tenant image unverified because snouty and external docs were unavailable)`):** Workload-level assertions can run via Python (`OPENDHT_PYTHON=ON`) or a thin C++ driver; white-box SUT instrumentation (`src/`) will need the exact `antithesis_sdk.h` include/link flags from the target Antithesis environment.
- **Antithesis IPv6 Network Fault Injection (`(partial: OpenDHT builds and binds dual-stack IPv4+IPv6 sockets in Docker, but whether the Antithesis network fault injector perturbs IPv6 container links identically to IPv4 could not be verified offline)`):** Affects `dual-stack-bootstrap-convergence`; dual-stack properties also trigger via separate IPv4/IPv6 bootstrap startup races prior to fault injection.
- **Product-Contract Questions Requiring Maintainer Input (`(needs human input)` — detailed in per-property `Open Questions` & `Investigation Log`s):**
  1. `acked-put-retrievable`: Should `put`'s `DoneCallback(true, nodes)` guarantee `>= 1` remote replica stored the value, or is best-effort RPC completion under quota/policy/XOR-distance drop intentional? `(needs human input)`
  2. `storage-maintenance-no-unreplicated-loss`: Is `maintainStorage` intentionally wiping values with `<= 10m` remaining TTL (including all `USER_DATA`) without re-announcing them when closer nodes exist? `(needs human input)`
  3. `persisted-state-survives-restart`: Should `saveState`/`exportValues` preserve `permanent = true` across restarts instead of clamping `expiration` in `importValues`? `(needs human input)`
  4. `listener-no-premature-expire-with-live-replicas`: If sole `seq=2` replica `N1` dies while `N2..N4` hold `seq=1`, should `OpValueCache` retain `(id, seq=2)` or emit `expired = true`? `(needs human input)`
  5. `bootstrap-ping-reply-source-binding`: Does `NetworkEngine::process` omit `req->node->getAddr() == from` on anonymous `Ping` replies for multi-homed servers, or is it an oversight? `(needs human input)`
  6. `runner-callback-reentrancy-and-execution-context-safety`: Should synchronous `DhtRunner` getters (`getNodeInfo`, `getNodesStats`, `findCertificate`, etc.) be safe inside `DhtRunner` callbacks, or documented as caller-deadlock UB due to non-recursive `dht_mtx`? `(needs human input)`

---

## Category 1: Write Durability, Storage Quotas, & Replication

Covers end-to-end persistence of one-shot and permanent `put` values across Kademlia replicas, byte/count quota accounting (`Storage` / `StorageBucket`), `maintainStorage` replication handoff, and `saveState`/`loadState` (`exportValues`/`importValues`) durability.

### acked-put-retrievable — Acknowledged Puts Are Retrievable From Live Replicas

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | Any non-evicted value whose `DhtRunner::put` invokes `DoneCallback(true, nodes)` remains retrievable via `get` while within its TTL and at least one acknowledged replica is alive. |
| **Invariant** | `Always(found_matching_value, "acked_put_retrievable_from_live_replica")` in the workload driver during `ANTITHESIS_STOP_FAULTS` read checks for every acknowledged put within TTL whose `nodes` were not all terminated, paired with optional SUT branch instrumentation in `Dht::onAnnounce` (`src/dht.cpp:2832`) when `AnnounceValue` drops a value despite `NetworkEngine` sending `sendValueAnnounced`. `Always` matches because losing an acknowledged unexpired write on live within-quota replicas is an unconditional safety violation. |
| **Antithesis Angle** | Explores asymmetric routing-table divergence (`onAnnounce` XOR-distance drop at `src/dht.cpp:2792`, exercised by spawning `>= 4` temporary non-client `DhtRunner`s so routing tables reach `>= TARGET_NODES = 8`), wall-clock skew truncating `"c"` `to_time_t(created)` (`src/dht.cpp:2787, 1438`), and storage quota eviction (`src/dht.cpp:1476`) racing with unconditional `sendValueAnnounced` ACKs (`src/network_engine.cpp:772`). |
| **Why It Matters** | Applications (such as Jami peer/account discovery and message delivery) treat `put` completion with `ok = true` as confirmation that peers can look up the published record. |

**Open Questions:**

- Should `put`'s `DoneCallback(true, nodes)` guarantee that at least one remote replica stored the value, or is best-effort RPC completion (even when every remote replica silently drops `onAnnounce` due to quota/policy/distance) intentional? `(needs human input)`

### permanent-put-survives-expiry-and-churn — Permanent Puts Survive Value TTL Expiry and Replica Churn

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | A value published with `permanent = true` and not cancelled remains retrievable across multiple `ValueType::expiration` intervals despite transient packet loss and replica churn, provided either the permanent writer remains alive or at least one acknowledged storage replica survived without restart. |
| **Invariant** | `Always(!fetched.empty() && fetched[0]->data == expected, "permanent_put_retrievable_beyond_ttl")` checked by an independent reader node after `ANTITHESIS_STOP_FAULTS` + convergence once `elapsed > 2 * expiration` on `ValueType(100, expiration = 15s)` (both on isolated keys and on keys co-hosting a longer-lived `USER_DATA` value + active listener), paired with `Reachable("permanent_put_refresh_404_reannounce_reached")` (`src/dht.cpp:697`) and optional SUT check in `Dht::storageRefresh` (`src/dht.cpp:2885`). `Always` matches because post-heal reads of an active permanent put with a live writer or surviving replica must always recover the value. |
| **Antithesis Angle** | Packet delays around `expiration - REANNOUNCE_MARGIN (10s)` open the window between `SELECT id, seq` probe and `Refresh` where `vid` expires on the replica while `store[h]` stays alive via a co-located value or listener, causing `storageRefresh` (`src/dht.cpp:2892`) to return `true` (`200 OK`) instead of `404 NOT_FOUND`. |
| **Why It Matters** | Long-lived device certificates and presence announcements rely on `permanent = true`; silent refresh false-positives make nodes vanish from the DHT after their initial TTL even while running continuously. |

**Open Questions:**

- None

### storage-accounting-and-quota-bounds — Storage Byte/Count Totals Match Live Entries and Respect Quotas

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | Incremental storage counters (`total_store_size`, `total_values`), per-IP `StorageBucket` totals, and `local_store_quota` always equal the exact sum of live stored values and stay within configured remote and local byte limits. |
| **Invariant** | SUT-side `Always` (`"storage_accounting_matches_live_entries_and_quotas"`) at the end of `Dht::storageStore`, `Dht::expireStore`, and `Dht::maintainStorage` verifying exact byte/count equality across `store`, `local_store_quota`, and `store_quota` (paired with `Reachable("remote_storage_quota_eviction_executed")` in `expireStore()`), plus workload `Always` polling `getStoreSize()` for absence of unsigned `size_t` underflow and compliance with `max_store_size` + `max_local_store_size`. `Always` matches because accounting conservation and quota invariants must hold after every state transition. |
| **Antithesis Angle** | Interleaves size-changing signed edits, remote-to-local ownership overwrites (`Storage::store` bucket reassignment at `src/storage.h:227`), `importValues`, `maintainStorage` `clear()`, and multi-IP quota eviction (`src/dht.cpp:1597-1623`). |
| **Why It Matters** | Any `size_t` underflow in `total_store_size` triggers mass eviction of valid remote data, while any stale `(InfoHash, Value::Id)` entry in `StorageBucket` causes an uninterruptible infinite `while (true)` loop on `dht_thread` (`src/dht.cpp:1605`). |

**Open Questions:**

- None

### storage-maintenance-no-unreplicated-loss — Storage Maintenance Never Wipes Values Without Live Closer Replicas

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | When `Dht::maintainStorage` discards local storage for a key because closer nodes exist, every unexpired value remains retrievable from the cluster after convergence. |
| **Invariant** | `AlwaysOrUnreachable(value_still_retrievable, "storage_maintenance_preserves_value_availability")` evaluated after `ANTITHESIS_STOP_FAULTS` whenever `Dht::maintainStorage` (`src/dht.cpp:2189-2195`) executes its `!want4 && !want6` local `clear()` path — driven in `< 2s` via `DhtRunner::shutdown(cb, false)` on an in-process/diagnostic storage `DhtRunner` so wiped keys are directly observable without waiting `10m`. `AlwaysOrUnreachable` matches because maintenance handoff only triggers when closer peers join both active families or graceful shutdown runs, and every execution must preserve unexpired data. |
| **Antithesis Angle** | Drops or delays the asynchronous `announce()` packets fired by `maintainStorage` right as `storage.second.clear()` synchronously wipes the local copy (`src/dht.cpp:2192`), and exercises sparse `< 8`-node routing tables where `maintainStorage` omits the `nodes.size() >= TARGET_NODES` check. |
| **Why It Matters** | Node joins and graceful shutdowns should increase or preserve replication, not silently destroy the only copy of unexpired DHT records. |

**Open Questions:**

- Is `maintainStorage` intentionally discarding values with `<= 10 minutes` remaining lifetime (including all default `USER_DATA` values) without re-announcing them when closer nodes exist, or is `MAX_STORAGE_MAINTENANCE_EXPIRE_TIME` miscalibrated relative to `USER_DATA.expiration`? `(needs human input)`

### persisted-state-survives-restart — Exported/Persisted Values and Routing State Survive Node Restart Within TTL

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | Unexpired values exported via `saveState` / `exportValues` are restored intact with valid TTL and payload upon `loadState` / `importValues`, and corrupted/truncated state files from mid-write crashes never prevent node startup. |
| **Invariant** | `AlwaysOrUnreachable(restored_values_match_and_node_starts, "persisted_unexpired_values_survive_restart")` on node restart paths using `persist_path` or `exportValues`/`importValues`. `AlwaysOrUnreachable` matches because persistence is an optional feature path that must preserve unexpired values whenever exercised. |
| **Antithesis Angle** | Injects container kills during `Dht::saveState`'s non-atomic in-place `std::ofstream` write (`src/dht.cpp:2921`), wall-clock shifts across `to_system_time`/`from_system_time`, and restarts after `> type.expiration` where `importValues` passes `permanent = false` (`src/dht.cpp:2466`). |
| **Why It Matters** | Bootstrap and storage nodes configured with `persist_path` rely on state files to avoid cold-start data loss and routing amnesia across restarts. |

**Open Questions:**

- Is `exportValues()` / `saveState()` intended to preserve `permanent = true` across restarts, or are applications expected to re-issue `put(..., permanent = true)` manually on startup? `(needs human input)`

---

## Category 2: Read Monotonicity, Subscriptions (`listen`), & Multi-Tier Caching

Covers sequence-number ordering and deduplication across `Dht::get`, per-peer `ValueCache`, and multi-source `OpValueCache` / `SearchCache` subscriptions, including single-stack socket behavior.

### signed-edit-monotonicity — Signed Value Edits Never Regress in Sequence Number

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | Across all storage nodes and active `listen` callbacks, updates for a signed `(InfoHash, Value::Id)` strictly increase in `seq`, preserve the original `owner`, and carry a valid signature. |
| **Invariant** | `Always(v->seq > prev_seq && v->owner->getId() == initial_owner && v->checkSignature(), "signed_value_seq_strictly_monotonic_and_owner_immutable")` on every `expired = false` listener delivery and white-box `Storage` edit of signed values. `Always` matches because version rollback or owner substitution is never valid on any signed edit. |
| **Antithesis Angle** | Reorders, delays, and replays UDP `AnnounceValue` and `UpdateValue` packets across multi-version edit chains while partitioning subsets of replicas. |
| **Why It Matters** | Editable DHT records (e.g., revocations, profile/device updates) become vulnerable to replay rollback if out-of-order packets regress `seq`. |

**Open Questions:**

- None

### get-callback-no-seq-regression — Single `get` Operation Never Emits Stale Sequence After Newer Sequence

| | |
|---|---|
| **Priority** | Medium |
| **Type** | Safety |
| **Property** | Within any single `DhtRunner::get` invocation on an editable signed value, once `GetCallback` emits `(vid, seq_hi)`, it never subsequently emits `(vid, seq_lo)` with `seq_lo <= seq_hi`. |
| **Invariant** | `Always(seen.find(v->id) == seen.end() || v->seq > seen[v->id], "single_get_no_stale_seq_after_newer_seq")` inside the workload's `get` callback for serialized signed edits. `Always` matches because a single read operation must never regress from a newer verified version to an older version or emit duplicate copies of the same version. |
| **Antithesis Angle** | Delays edit propagation to half the replicas of `h`, then runs cold `Dht::get(h)` while reordering `GetValues` replies so fast fresh replicas and slow stale replicas interleave into `GetStatus::values` (`src/dht.cpp:1187`: `!(*it->second == *v)` without `seq` comparison). |
| **Why It Matters** | Callers using `node.get(h).get()` receive a vector whose trailing element for `vid` can be an overwritten stale version (`[seq=2, seq=1]`) or contain duplicate `[seq=2, seq=1, seq=2]` entries. |

**Open Questions:**

- None

### listener-no-premature-expire-with-live-replicas — Active Listener Never Emits False Expiration While Synced Replicas Hold Value

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | An active uncanceled `listen` subscription never leaves a live, unexpired `Value::Id` absent (falsely expired) from its materialized view while reachable synced replicas still store that `Value::Id`. |
| **Invariant** | `Always(!(listener_view_missing_vid && network_still_holds_vid), "listener_no_premature_expire_while_replicas_live")` checked after `ANTITHESIS_STOP_FAULTS` by comparing each subscriber's callback-reconstructed active value set against network `get(h)` for unexpired values. `Always` matches because false expiration corrupts the subscriber's live state view permanently (since lagging replicas only send `"re"` refreshes and never re-add). |
| **Antithesis Angle** | Delivers a `seq=2` edit to only 1 of 4 `LISTEN_NODES` (resetting `OpValueCache` `refCount = 1` at `src/op_cache.cpp:22`) and then partitions/kills that single node while the other 3 still hold live `seq=1`; also exercises `storageStore` quota-eviction ordering (`tellListenerExpired` before `tellListener` at `src/dht.cpp:1480-1481`) and wall-clock skew on ID-only push expirations (`src/op_cache.cpp:64`). |
| **Why It Matters** | Presence, call signaling, and chat listeners drop live peers/messages permanently if `OpValueCache` emits a false terminal `expired = true`. |

**Open Questions:**

- When `N1` holds `seq=2` and `N2..N4` still hold `seq=1`, if `N1` dies before `seq=2` replicates, should `OpValueCache` keep `(id, seq=2)` alive while `N2..N4` confirm live ownership of `id`, or emit `expired=true` for `seq=2`? `(needs human input)`

### listen-eventual-delivery-and-cancel-cleanup — Active Listeners Eventually Observe Published Values and Cease Delivery After Cancellation

| | |
|---|---|
| **Priority** | High |
| **Type** | Liveness |
| **Property** | After network faults heal, every active `listen` subscriber eventually receives unexpired values published to its key, and cancelled listeners cease firing callbacks once processed on `dht_thread`. |
| **Invariant** | `Sometimes(all_active_listeners_converged_after_heal, "active_listener_eventually_observes_published_value")` evaluated after `ANTITHESIS_STOP_FAULTS` (`>= 25s` recovery window), paired with a post-barrier cancellation check. `Sometimes` matches because pub/sub delivery can be delayed during active packet loss/partitions, but post-heal convergence must occur during runs. |
| **Antithesis Angle** | Injects UDP packet drops, `> 650ms` container CPU pauses (`RX_QUEUE_MAX_DELAY` mass packet discard at `src/dhtrunner.cpp:741-756`), and ~22s asymmetric `storage -> subscriber` drops where `sendUpdateValues`'s no-op `on_expired` (`src/network_engine.cpp:1556`) + `storageAddListener` skipping resync on surviving `10m` `socket_id` (`src/dht.cpp:1518-1519`, `src/storage.h:304`) permanently blackhole updates, alongside `OP_MARGIN` (`60s`) local `OpCache` cancellation cleanup. |
| **Why It Matters** | Ensures `SearchNode::listenStatus` and `ValueCache` recover from unsync/expiry transitions rather than wedging in a permanently silent state. |

**Open Questions:**

- None

### single-stack-listen-token-valid-and-cancellable — `listen` Returns Non-Zero Cancellable Token on Single-Stack IPv4 or IPv6 Nodes

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | Calling `DhtRunner::listen` on a running IPv4-only or IPv6-only node returns a non-zero listener token whose `cancelListen` cleanly removes all underlying `Search` listeners. |
| **Invariant** | `AlwaysOrUnreachable(resolved_token != 0 && cancel_succeeds_without_orphan_search_listener, "single_stack_listen_returns_valid_token_without_leak")` whenever `listen` is invoked on a single-stack node (`hasIPv4() ^ hasIPv6()`). `AlwaysOrUnreachable` matches because single-stack mode is configuration-dependent, and every `listen` call in that mode must return a valid, cancellable handle. |
| **Antithesis Angle** | Exercises both single-stack `Dht::listen` (`src/dht.cpp:1063-1068`, where `token6 == 0` leaks uncancellable `token4` on IPv4-only nodes and `token4 == 0` breaks IPv6-only nodes) and concurrent `listen` -> `cancelListen` races across `pending_ops` drain and asymmetric IPv4/IPv6 network partitions on dual-stack nodes. |
| **Why It Matters** | Production deployments in IPv4-only Docker/Kubernetes networks or IPv6-only mobile networks suffer 100% broken `listen` tokens and permanent memory/traffic leaks. |

**Open Questions:**

- None

### where-select-query-and-multiplex-isolation — `Where`/`Select` Query Accuracy & Multi-Query Multiplexing Isolation

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety + Liveness |
| **Property** | `get` and `listen` operations using `Where` predicates and `Select` field projections return/deliver every matching value (and only matching values/fields) without stalling or cross-cancelling coexisting queries on the same `InfoHash`. |
| **Invariant** | `Always(matches_where_and_select_and_isolated_from_sibling_cancel, "where_select_query_matches_exact_predicate")` across all filtered/projected `get` and `listen` callbacks, paired with `Sometimes(narrow_get_completed_without_stall, "narrow_get_completes_alongside_broad_query")` for overlapping broad and narrow `get` calls. `Always` + `Sometimes` match because predicate/isolation safety must hold on every callback while non-stalling completion of multiplexed queries is a liveness guarantee. |
| **Antithesis Angle** | Interleaves overlapping `Where{}` (`SELECT *`), `Where().id(x)`, and projected `Select({Field::Id, Field::SeqNum})` `get`/`listen`/`cancelListen` operations under packet reordering — directly exercising `Select::isSatisfiedBy` returning `false` against `SELECT *` (`src/value.cpp:579`) and `SearchNode::canGet` vs. `isDone` `Sp<Query>` pointer-lookup stalls (`src/search.h:197-203, 255-258`). |
| **Why It Matters** | Internal `OpValueCache` ID/seq probes, `Pht` lookups, and application filtered subscriptions rely on `Where`/`Select` multiplexing to avoid missing updates or hanging concurrent reads on hot keys. |

**Open Questions:**

- None

---

## Category 3: Routing, Dual-Stack Bootstrap, & Wire Protocol Integrity

Covers dual-stack Kademlia bootstrap liveness, routing-bucket admission invariants, large-value UDP fragmentation/reassembly, bootstrap `Ping` source validation, and error-reply state-machine transitions.

### dual-stack-bootstrap-convergence — Dual-Stack Nodes Converge Both IPv4 and IPv6 Routing Planes

| | |
|---|---|
| **Priority** | High |
| **Type** | Liveness |
| **Property** | A dual-stack node configured with reachable IPv4 and IPv6 bootstrap peers eventually populates good routing-table nodes in both `AF_INET` and `AF_INET6`. |
| **Invariant** | `Sometimes(stats4.good_nodes > 0 && stats6.good_nodes > 0, "dual_stack_node_converges_both_ipv4_and_ipv6")` checked after `ANTITHESIS_STOP_FAULTS` on dual-stack nodes bootstrapped against reachable IPv4 and IPv6 peers. `Sometimes` matches because bootstrap convergence is an eventual progress property after transient startup packet loss heals. |
| **Antithesis Angle** | Delays or drops initial IPv6 `Ping` packets while IPv4 `Ping` succeeds immediately, triggering `Dht::onConnected()` -> `stopBootstrap()` (`src/dht.cpp:2243, 2268`) while `dht6` is still `Disconnected`, alongside IPv4 `else if` socket poll priority (`src/network_utils.cpp:259-263`). |
| **Why It Matters** | Prematurely cancelling bootstrap strands one address family permanently `Disconnected`, partitioning dual-stack nodes from single-stack peers on the stranded family. |

**Open Questions:**

- Does the target Antithesis container environment support dual-stack IPv6 container networking and IPv6 fault injection out of the box? `(partial: OpenDHT Dockerfiles build full IPv6 support, but Antithesis hypervisor/network fault-injector IPv6 behavior could not be verified without snouty or external docs)`

### routing-table-excludes-clients-and-wrong-network — Routing Buckets Never Contain Client-Mode Nodes or Cross-Network Peers

| | |
|---|---|
| **Priority** | Medium |
| **Type** | Safety |
| **Property** | Kademlia routing buckets (`dht4.buckets`, `dht6.buckets`) never admit `is_client` nodes, self (`myid`), mismatched address families, or peers from a different `NetId`. |
| **Invariant** | SUT-side `Always(!n->isClient() && n->id != myid && n->getFamily() == b.af, "routing_buckets_exclude_clients_self_and_wrong_netid")` over all bucket nodes and `cached` slots, plus workload `Always` verifying zero `exportNodes()` contamination from `client_mode = true` or wrong-`NetId` containers. `Always` matches because routing-table exclusion of clients and foreign networks is a strict structural invariant. |
| **Antithesis Angle** | Drives `ValueUpdate` traffic from `client_mode = true` nodes (exposing `src/network_engine.cpp:635` calling `onNewNode(node, 2)` without `if (not node->isClient())`) alongside cross-`NetId` UDP packets under churn. |
| **Why It Matters** | Admitting ephemeral/NATed mobile clients into routing buckets and advertising them via `FindNode` degrades lookup latency and wastes UDP retries across the overlay. |

**Open Questions:**

- None

### fragmented-payload-integrity-and-bounded-buffers — Fragmented Large Values Reassemble Exact Payloads With Bounded Partial Buffers

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | Multi-packet values (`> 600` bytes up to `64 KiB`) always reassemble with intact payload digests, and `NetworkEngine` partial-message buffers drain to zero within `RX_MAX_PACKET_TIME` (`10s`) after quiescent windows. |
| **Invariant** | `Always(payload_sha256_valid && (active_traffic || partial_count == 0), "fragmented_value_reassembles_intact_with_bounded_rx_buffers")` across all `get`/`listen` deliveries and post-quiescent `NetworkEngine::getPartialCount()` checks, paired with `Reachable("out_of_order_early_value_fragment_buffered")` (`src/network_engine.cpp:525`). `Always` matches because corrupted payload reassembly or leaked partial-message memory is never acceptable. |
| **Antithesis Angle** | Drops, reorders, and duplicates `MTU = 1280` `"y":"p"` fragments across `3s` `GetValues` retries that reuse the same `Tid` while concurrent edits alter the stored value — exercising the cross-attempt `PartialValue` fragment-splicing hazard (`src/network_engine.cpp:602-622`, `src/parsed_message.h:139-173`). |
| **Why It Matters** | Certificates, SDP/ICE payloads, and encrypted blobs routinely exceed `600` bytes (`MAX_PACKET_VALUE_SIZE`); silent cross-retry byte splicing corrupts unsigned payloads without error. |

**Open Questions:**

- None

### bootstrap-ping-reply-source-binding — Anonymous Bootstrap Ping Replies Only Bind From Solicited Endpoint

| | |
|---|---|
| **Priority** | Medium |
| **Type** | Safety |
| **Property** | Replies completing an anonymous bootstrap `Ping` (`InfoHash::zero()`) originate from the exact `SockAddr` to which the `Ping` was sent. |
| **Invariant** | Passive zero-overhead SUT-side `AlwaysOrUnreachable(expected_addr == from, "anonymous_ping_reply_matches_solicited_sockaddr")` in `NetworkEngine::process` (`src/network_engine.cpp:651-656`) whenever `requests.find(msg->tid)` matches an anonymous request (without spending active workload budget forging UDP `Tid`s). `AlwaysOrUnreachable` matches because anonymous pings only execute during endpoint bootstrap/pingNode, and every completion must match the solicited peer. |
| **Antithesis Angle** | Observe whether honest multihomed responders use a different source endpoint under link changes. Use this evidence to decide whether endpoint equality is an appropriate invariant. |
| **Why It Matters** | Prevents accidental or off-path `tid = 1` replies from hijacking bootstrap slots and dropping the legitimate bootstrap node's `Pong`. |

**Open Questions:**

- Is `requests.find(msg->tid)` intentionally omitting `req->node->getAddr() == from` to tolerate multi-homed bootstrap servers replying from a non-bound interface IP, or is it an oversight relative to `isExpectedReply` (`src/network_engine.cpp:51`)? `(needs human input)`

### transient-error-no-permanent-peer-blackout — Transient Empty-Token or Rotated-Token Errors Do Not Permanently Partition Healthy Peers

| | |
|---|---|
| **Priority** | Medium |
| **Type** | Liveness |
| **Property** | Healthy peers recover bidirectional RPC and storage replication after token secret rotations or peer restarts on the same `(IP, port)`. |
| **Invariant** | `Sometimes(all_healthy_peers_mutually_reachable_and_replicating, "peer_communication_recovers_after_token_or_restart_fault")` after `ANTITHESIS_STOP_FAULTS` following container restarts on fixed `IP:port` and token-invalidation cycles. `Sometimes` matches because recovery requires retry/resync rounds after faults stop. |
| **Antithesis Angle** | Combines static-IP container restarts (which randomize `secret`/`old_secret` while keeping `myid` via `loadState`) and partitions to trigger `401` cascades (`Refresh + 401` expiring `Node` after 22s) and checks that `NetworkEngine::blacklist` (`std::set<SockAddr>`, `src/network_engine.cpp:475`) never permanently isolates honest peers. |
| **Why It Matters** | Long-running DHT nodes must self-heal after peer restarts and secret rotations without requiring full process restarts. |

**Open Questions:**

- None

### no-orphaned-pending-request-after-error-reply — Protocol Error Replies Never Leave Detached Pending Requests in Scheduler

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | Receiving a `MessageType::Error` reply for a known `Request` never leaves that `Request` in `State::PENDING` after `Node::received` has already erased its `Tid` from `Node::requests_`. |
| **Invariant** | SUT-side `Unreachable("network_engine_unhandled_error_detaches_pending_request")` at the unhandled-error fallthrough when `req != nullptr` (`src/network_engine.cpp:691`) in a cluster of honest OpenDHT peers (or `Always(!req->pending() || node->getRequest(req->getTid()) == req)`). `Unreachable` matches because entering the fallthrough with a matched `req` is an impossible/buggy protocol state transition that guarantees 3 unmatchable retries followed by `node.setExpired()`. |
| **Antithesis Angle** | Triggers `Refresh` within ~5–10s by restarting a static-IP `persist_path` peer (`dht-node-2`, which preserves `myid`/values while regenerating `secret`/`old_secret` at `src/dht.cpp:2905`) during an active `ValueType(100, expiration = 15s)` permanent `put`, hitting the missing `Refresh && UNAUTHORIZED` case at `src/network_engine.cpp:680`. |
| **Why It Matters** | One unhandled `401` on `Refresh` causes 22 seconds of unmatchable retry spam and then marks the entire remote `Node` expired, severing all active listeners and requests to that peer. |

**Open Questions:**

- None

### token-rotation-recovery-reached — Token-Flush and Refresh-404 Re-Announce Paths Are Exercised

| | |
|---|---|
| **Priority** | Medium |
| **Type** | Reachability |
| **Property** | Antithesis runs actively exercise both `Dht::onError(UNAUTHORIZED)` token-flush recovery and `Refresh -> Error 404 -> AnnounceValue` permanent-put re-announcement. |
| **Invariant** | Two distinct `Reachable` assertions (SUT-side or custom `dht::Logger` hook): `Reachable("dht_on_error_unauthorized_token_flush_reached")` at `src/dht.cpp:2514` and `Reachable("dht_permanent_put_refresh_404_reannounce_reached")` at `src/dht.cpp:697`. `Reachable` matches because confirming these rare error-recovery branches execute prevents short test durations (`< 30m` default secret rotation) from silently leaving recovery logic untested. |
| **Antithesis Angle** | Uses static-IP container restarts (regenerating random `secret`s) and short-TTL (`15s`) permanent puts under packet loss/quota eviction so Antithesis explores fault schedules starting from `401` and `404` recovery checkpoints. |
| **Why It Matters** | Without reachability confirmation, default 15–45 minute secret rotation timers would mask broken `401`/`404` recovery paths throughout short Antithesis campaigns. |

**Open Questions:**

- None

---

## Category 4: Security, Identity, & Cryptographic Guarantees

Covers write-token validation, cryptographic signature/ownership enforcement (`SecureDht`), content-addressed certificate storage, and end-to-end AEAD/PK confidentiality (`putEncrypted`).

### unauthorized-mutation-rejected — Forged Tokens, Unauthorized Edits, and Spoofed Owners Never Mutate Storage

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | Invalid write tokens, tampered signatures, cross-identity signed edits (`owner` mismatch), unsigned `USER_DATA` overwrites, and hash-mismatched `CERTIFICATE_TYPE` blobs never overwrite or corrupt honest nodes' stored values. |
| **Invariant** | `Always(observed_value_matches_authorized_writer_state, "unauthorized_write_or_edit_never_mutates_storage")` verified across all honest `get` and `listen` reads while a negative-test workload actor injects unauthorized/malformed edit attempts. `Always` matches because authorization and cryptographic ownership checks must hold without exception. |
| **Antithesis Angle** | Interleaves unauthorized edit/overwrite packets with legitimate multi-identity `putSigned` updates, packet replays, and node restarts. |
| **Why It Matters** | OpenDHT operates on open untrusted networks; any `storePolicy` or `editPolicy` bypass allows arbitrary record hijacking or censorship. |

**Open Questions:**

- None

### encrypted-value-confidentiality-and-delivery — `putEncrypted` Delivers Decrypted Plaintext Exclusively to Intended Recipient Across Cold Certificate Discovery

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | Every `putEncrypted` operation that reports `DoneCallback(true)` is decryptable with verified sender identity by the intended recipient and never exposes plaintext to bystander nodes. |
| **Invariant** | `AlwaysOrUnreachable(bystander_never_observes_plaintext && recipient_decrypts_exact_payload_and_owner, "encrypted_put_decrypted_only_by_intended_recipient")` evaluated whenever `putEncrypted` succeeds (`ok == true`). `AlwaysOrUnreachable` matches because `putEncrypted` can legitimately report `ok == false` if cold `findCertificate` lookup fails under partition, while every `ok == true` completion must guarantee recipient decryptability and bystander opacity. |
| **Antithesis Angle** | Races cold `putEncrypted` (requiring `findPublicKey` -> DHT `get(CERTIFICATE_TYPE)`, `src/securedht.cpp:130, 404`) against recipient startup certificate publication (`addOnConnected`, `src/securedht.cpp:41`) under packet loss. |
| **Why It Matters** | Encrypted peer signaling (e.g., Jami ICE candidates and call offers) depends on both cold certificate discovery and strict AEAD recipient isolation. |

**Open Questions:**

- None

---

## Category 5: Concurrency, Socket Resilience, & Lifecycle Transitions

Covers multi-threaded interaction between caller threads, `dht_thread`, `UdpSocket::rcv_thread`, and `ThreadPool` / `ExecutionContext` across socket errors, stalls, and shutdown.

### socket-error-rebind-no-deadlock — UDP Socket Error Recovery and Connectivity Changes Complete Without Deadlock

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | `UdpSocket` error recovery (`openSockets`) and `connectivityChanged` transitions never deadlock `dht_thread` or `rcv_thread` under concurrent inbound/outbound UDP traffic. |
| **Invariant** | Watchdog `AlwaysOrUnreachable(now - last_dht_loop_tick < 10s, "udp_socket_error_recovery_and_rebind_completes_without_deadlock")` whenever socket rebind/error recovery or `connectivityChanged` executes, paired with `Reachable("udp_socket_error_reopen_path_reached")` (`src/network_utils.cpp:178`, driven via explicit container interface/netfilter `REJECT` triggers since virtual packet drops alone may not surface local socket `errno`) and optional SUT lock-order check on `UdpSocket::lock`. `AlwaysOrUnreachable` matches because socket-error rebind paths are fault-triggered and must never wedge the event loop when entered. |
| **Antithesis Angle** | Explores `UdpSocket::sendTo` hitting `EPIPE`/`ENOTCONN`/`ECONNRESET` (`src/network_utils.cpp:178-183`), where `dht_thread` holds non-recursive `UdpSocket::lock` across `openSockets()` -> `stop()` -> `rcv_thread.join()` (deadlocking against `rcv_thread` acquiring `lock` in `onReceived`) and recursively calls `sendTo()` under the same `lock`. |
| **Why It Matters** | A single socket error during active traffic permanently freezes the entire `DhtRunner` instance and hangs `join()`. |

**Open Questions:**

- None

### connecting-state-and-stall-progress — Queued Client Operations Make Progress Across Bootstrap Delays and Worker Stalls

| | |
|---|---|
| **Priority** | High |
| **Type** | Liveness |
| **Property** | Client operations (`get`, `put`, `listen`) submitted before or during `NodeStatus::Connecting` and across `> 650ms` worker/DNS stalls eventually drain and invoke completion callbacks once connectivity heals. |
| **Invariant** | `Sometimes(all_submitted_ops_invoked_done_callback, "queued_client_ops_complete_after_connecting_and_worker_stalls")` evaluated after `ANTITHESIS_STOP_FAULTS`. `Sometimes` matches because operations are intentionally held while `Connecting` (`src/dhtrunner.cpp:676`), so eventual draining after fault healing is a liveness guarantee. |
| **Antithesis Angle** | Combines CPU pauses `> 650ms` (`RX_QUEUE_MAX_DELAY`, `src/dhtrunner.cpp:693`, dropping queued `Pong` packets), slow DNS resolution in synchronous `Dht::bootstrap` (`src/dht.cpp:2282`), and dubious-only routing states that hold `status == NodeStatus::Connecting`. |
| **Why It Matters** | Applications submitting DHT calls during mobile handoff, DNS lag, or CPU contention hang indefinitely if `NodeStatus::Connecting` + `RX_QUEUE_MAX_DELAY` form a feedback stall. |

**Open Questions:**

- None

### graceful-shutdown-drains-ops-cleanly — `shutdown()` and `ExecutionContext::stop()` Drain In-Flight Work Without Hangs or Use-After-Shutdown

| | |
|---|---|
| **Priority** | Medium |
| **Type** | Safety |
| **Property** | Concurrent operation submission (`get`, `put`, `cancelPut`, `listen`, `cancelListen`, `setOnStatusChanged`) racing with `DhtRunner::shutdown(cb)` / `join()` and `ExecutionContext` teardown always invokes `cb` and joins within bounded time without data races or counter leaks. |
| **Invariant** | `Always(shutdown_cb_invoked_once && join_completed_within_bound, "shutdown_and_join_complete_cleanly_without_race_or_hang")` on every node stop/restart cycle (with ASan/UBSan enabled via `OPENDHT_SANITIZE=ON`). `Always` matches because clean lifecycle termination must hold on every shutdown regardless of concurrent API calls. |
| **Antithesis Angle** | Perturbs thread scheduling around `DhtRunner::cancelPut` (missing `running != State::Running` and `ongoing_ops` guards at `src/dhtrunner.cpp:855-867`), unsynchronized `statusCbs` mutation (`dhtrunner.h:471`), and `ExecutionContext::SharedState` `ongoingTasks` leak/order bugs (`include/opendht/thread_pool.h:129-160`). |
| **Why It Matters** | Prevents shutdown hangs and use-after-free crashes when client applications tear down or restart `DhtRunner` under active UI/background worker load. |

**Open Questions:**

- None

### runner-callback-reentrancy-and-execution-context-safety — `DhtRunner` Callback Re-Entrancy & `ExecutionContext` Teardown Safety

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety + Liveness |
| **Property** | Chaining asynchronous `DhtRunner` operations from inline user callbacks and stopping `ExecutionContext` instances (`DhtRunner` async DNS, `DhtProxyServer`/`DhtProxyClient` sessions) never deadlocks `dht_thread`, executes tasks after `stop()`, or leaks `ongoingTasks`. |
| **Invariant** | SUT-side `Always(!stop_completed || !executing_task, "execution_context_never_runs_tasks_after_stop_or_leaks_count")` in `ExecutionContext::SharedState` (`include/opendht/thread_pool.h:136-155`) plus workload `Sometimes(cycle_completed_within_5s, "reentrant_callback_and_context_stop_complete_without_hang")` across async callback chains (`listen` -> async `put`/`get`/`cancelListen`) and rapid `DhtProxyClient` / `bootstrap(host, service)` stop cycles. `Always` + `Sometimes` match because post-stop non-execution is an invariant while deadlock-free completion is liveness. |
| **Antithesis Angle** | Perturbs worker scheduling around `ExecutionContext::SharedState::destroy(false)` (which waits for `ongoingTasks == 0` *before* setting `destroyed = true` and leaks `ongoingTasks++` on early `if (destroyed) return;`, `include/opendht/thread_pool.h:133-149`), while testing `storage_mtx` vs. `dht_mtx` (`src/dhtrunner.cpp:217-218`) under re-entrant callback load. |
| **Why It Matters** | Real consumers (`Pht`, `DhtProxyServer`, Jami) chain DHT operations inside callbacks and rapidly tear down proxy/DNS contexts; `ExecutionContext` races cause use-after-stop crashes or permanent destructor hangs, while `dht_mtx` self-locks freeze `dht_thread`. |

**Open Questions:**

- Is calling synchronous `DhtRunner` inspection methods (`getNodeInfo`, `getNodesStats`, `getBoundPort`, `findCertificate`) from inside `DhtRunner` callbacks (`statusChangedCallback`, `ValueCallback`, `DoneCallback`) intended to be supported (e.g., via `std::recursive_mutex` or releasing `dht_mtx` before invoking user callbacks), or documented as undefined behavior / caller deadlock? `(needs human input)`

---

## Category 6: Optional Subsystems — HTTP Proxy & Prefix Hash Table

Covers the REST/push proxy tier (`DhtProxyServer` / `DhtProxyClient`) and the distributed `indexation::Pht` prefix trie layered over `DhtRunner`.

### proxy-session-parity-and-thread-safety — HTTP Proxy Operations Preserve Listen/Put Lifecycle Parity Without Connection or Search Races

| | |
|---|---|
| **Priority** | High |
| **Type** | Safety |
| **Property** | `DhtProxyClient` and `DhtProxyServer` preserve value/listener parity with native DHT nodes without racing on `searches_`, leaking `dht_->listen` tokens on reused HTTP connections, or dropping subscriptions under benign clock adjustments. |
| **Invariant** | `AlwaysOrUnreachable(active_proxy_listeners == 0_after_cleanup && proxy_put_values_match_native_dht, "proxy_client_server_ops_consistent_and_leak_free")` (with `OPENDHT_SANITIZE=ON` catching memory races). `AlwaysOrUnreachable` matches because proxy paths execute only on proxy-configured containers and must remain race- and leak-free whenever exercised. |
| **Antithesis Angle** | Exercises concurrent `DhtProxyClient::getPut`/`cancelPut` (missing `searchLock_` at `src/dht_proxy_client.cpp:590-632`) against `httpClientThread_`, pipelined HTTP `LISTEN` requests overwriting `listeners_[connection_id()]` (`src/dht_proxy_server.cpp:855`), and wall-clock jitter against `asio::system_timer` (`src/dht_proxy_server.cpp:956`). |
| **Why It Matters** | Mobile Jami clients rely heavily on `DhtProxyServer` / `DhtProxyClient`; leaked server-side listeners exhaust proxy memory/FD budgets and unlocked `searches_` erasures risk client crashes. |

**Open Questions:**

- None

### pht-split-and-lookup-completeness — Prefix Hash Table Lookups Remain Complete Across Concurrent Leaf Splits and Probabilistic Canary Updates

| | |
|---|---|
| **Priority** | Medium |
| **Type** | Safety |
| **Property** | Every unexpired `(key_spec, value)` entry whose `Pht::insert` completed with `ok = true` remains discoverable via `Pht::lookup` across leaf splits (`> 16` entries) and concurrent writer churn. |
| **Invariant** | `AlwaysOrUnreachable(found_expected_index_entry, "pht_inserted_keys_remain_discoverable_across_splits")` checked via `Pht::lookup` after `ANTITHESIS_STOP_FAULTS` + a `>= 15s` split-migration quiescence window with `Pht` writer instances kept alive, paired with `Reachable("pht_leaf_split_executed")` (`src/indexation/pht.cpp:536`). `AlwaysOrUnreachable` matches because PHT indexation is an optional higher-level subsystem whose acknowledged unexpired index entries must remain discoverable once asynchronous split migration settles. |
| **Antithesis Angle** | Inserts `> MAX_NODE_ENTRY_COUNT (16)` keys from multiple writers to trigger `Pht::split` (`src/indexation/pht.cpp:536-551`) while disconnecting/delaying an earlier writer (whose `checkPhtUpdate` `listen` was solely responsible for migrating its own entry!) or advancing past `USER_DATA.expiration` to test exponential $0.5^d$ canary decay (`src/indexation/pht.cpp:316-322`). |
| **Why It Matters** | Broken ancestor canaries or unmigrated split leaves cause `Pht::lookupStep` binary search to miss valid live records across an entire subtree. |

**Open Questions:**

- None
