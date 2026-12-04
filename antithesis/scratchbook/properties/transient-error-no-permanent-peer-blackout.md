# transient-error-no-permanent-peer-blackout — Transient Empty-Token or Rotated-Token Errors Do Not Permanently Partition Healthy Peers

- **Priority:** Medium
- **Type:** Liveness
- **Primary Assertion:** `Sometimes` (`"peer_communication_recovers_after_token_or_restart_fault"`)
- **Surfaced by Focuses:** Focus 3 (Failure Recovery), Focus 4 (Protocol Contracts), Focus 5 (Resource Boundaries)

## Evidence Trail & Relevant Code Paths

Two mechanisms in `Dht` and `NetworkEngine` convert transient or edge-case token anomalies into long-lived or permanent peer communication blackouts:

1. **Unbounded, Never-Expiring `NetworkEngine::blacklist` (`src/dht.cpp:2704-2707`, `src/network_engine.cpp:475-486`, `include/opendht/network_engine.h:488, 583`)**:
   - In `include/opendht/network_engine.h:488`, a constant `BLACKLISTED_MAX {10}` is declared, and `src/network_engine.cpp:475` comments `"/*blacklist is an LRU cache*/"`.
   - **Verified Reality**: `blacklist` is `std::set<SockAddr> blacklist;` (`network_engine.h:583`)! `blacklistNode` inserts `n->getAddr()`, expires `n`, cancels all searches/buckets referencing `n`, and **never evicts or expires any `SockAddr` from `blacklist`** — not even on `connectivityChanged()` (`src/network_engine.cpp:327-338` clears `partial_messages`, not `blacklist`!)!
   - Once `isNodeBlacklisted(from)` is true, `processMessage` drops all inbound traffic from `from` (`line 500`), and `sendFindNode`/`sendGetValues`/`sendAnnounceValue`/`sendRefreshValue`/`sendListen` refuse to send to `from` forever!
   - Trigger: `Dht::onGetValuesDone` (`src/dht.cpp:2704-2707`) calls `blacklistNode(node)` whenever a `GetValues` `Reply` has `a.ntoken.empty()` (`"Bogus node ... didn'tPer provide a token"`). For instance, if a custom/proxy responder or version mismatch ever omits `"token"`, or a container IP:port is recycled after a buggy peer leaves, that `SockAddr` is permanently dead for the process lifetime!
2. **Peer Expiration Cascade on `Refresh` + `401 UNAUTHORIZED` (`src/network_engine.cpp:662, 680`)**:
   - When a replica rotates both token secrets (`secret` and `old_secret`) while a peer was partitioned and then receives `Refresh`, it replies `Error 401 UNAUTHORIZED`.
   - Because `NetworkEngine::process` omits `Refresh` from the `UNAUTHORIZED` handler (`line 680`), the sender fails to flush its stale token and instead lets `requestStep` time out 3 times (`~22s`), calling `node.setExpired()` (`src/network_engine.cpp:382`) — tearing down every active request and listener socket to that healthy peer!

## Failure Scenario

1. Node `A` and Node `B` hold active permanent puts and listeners across each other.
2. Antithesis injects a partition spanning two secret rotations (or workload triggers `connectivityChanged` / node restart on the same container `IP:port` / `Refresh` with stale token).
3. `B` replies `Error 401` to `A`'s `Refresh`. `A` fails to run `onError(UNAUTHORIZED)` token flush, expires `B` after 22s, and must re-discover `B` from scratch via `bucketMaintenance` / `Search` — or if `blacklistNode` was triggered, `A` **never** communicates with `B`'s `SockAddr` again even after `ANTITHESIS_STOP_FAULTS`!

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** in both production code and `tests/`.
- **Workload-side & SUT-side instrumentation**:
  After partitions, container restarts on fixed `IP:port`, and token rotations heal (`ANTITHESIS_STOP_FAULTS`), assert `Sometimes(all_healthy_peers_mutually_reachable_and_replicating, "peer_communication_recovers_after_token_or_restart_fault")`, and on SUT side inspect `blacklist.size() <= BLACKLISTED_MAX` if blacklisting is triggered.

## Open Questions

- None

### Investigation Log

#### Can an honest OpenDHT node ever send an empty `ntoken` in `GetValues` / `FindNode` `Reply`?

- **Examined:** `src/dht.cpp:2548-2575` (`onFindNode`, `onGetValues`), `src/network_engine.cpp:1405-1455` (`sendNodesValues`), `src/dht.cpp:1605-1636` (`makeToken`).
- **Found:** Honest `Dht::onFindNode` and `Dht::onGetValues` always populate `answer.ntoken = makeToken(node->getAddr(), false)` (`TOKEN_SIZE = 32` bytes), except when `onGetValues` receives `!hash` (where it throws `DhtProtocolException` -> `Error`, not `Reply`). Thus two honest current-version OpenDHT nodes will not trigger `a.ntoken.empty()`, whereas any malformed/legacy peer or recycled container IP after a faulty peer triggers permanent `std::set<SockAddr>` blacklisting because `BLACKLISTED_MAX = 10` (`network_engine.h:488`) was never wired up.
- **Conclusion:** Question resolved; both the `Refresh + 401` `setExpired()` cascade and dead `BLACKLISTED_MAX` code are verified.
