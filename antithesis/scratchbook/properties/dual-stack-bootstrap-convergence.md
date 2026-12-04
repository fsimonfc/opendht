# dual-stack-bootstrap-convergence — Dual-Stack Nodes Converge Both IPv4 and IPv6 Routing Planes

- **Priority:** High
- **Type:** Liveness
- **Primary Assertion:** `Sometimes` (`"dual_stack_node_converges_both_ipv4_and_ipv6"`)
- **Surfaced by Focuses:** Focus 7 (Distributed Coordination), Focus 8 (Lifecycle Transitions)

## Evidence Trail & Relevant Code Paths

OpenDHT runs two independent Kademlia routing planes (`dht4` and `dht6`, `src/dht.cpp:40-65`) inside a dual-stack node, yet couples their bootstrap state machine through a single `bootstrapJob` and an aggressive early-stop rule:

1. **Premature `stopBootstrap()` on single-family connection (`src/dht.cpp:42-48, 2241-2244, 2304-2309`)**:
   - `Dht::updateStatus()` (`src/dht.cpp:42-48`):
     ```cpp
     auto status = std::max(stat4, stat6);
     if (status == NodeStatus::Connected && old == NodeStatus::Disconnected
         || (old == NodeStatus::Connecting && (stat4 == NodeStatus::Connected && stat6 != NodeStatus::Connected ...)))
     ```
     Wait: whenever `status` (`std::max(stat4, stat6)`) transitions into `NodeStatus::Connected` for the first time (`old != Connected`), `Dht::onConnected()` (`src/dht.cpp:2241-2244`) calls `stopBootstrap()`, cancelling `bootstrapJob` and clearing `bootstrap_nodes` backoff!
   - Furthermore, inside `Dht::bootstrap()` (`src/dht.cpp:2268-2276`):
     ```cpp
     if (dht4.status != NodeStatus::Disconnected || dht6.status != NodeStatus::Disconnected) {
         bootstrapJob.reset();
         return;
     }
     ```
     `Dht::bootstrap()` refuses to run unless **both** `dht4.status == Disconnected` AND `dht6.status == Disconnected`!
2. **Socket-layer IPv4 `else if` starvation (`src/network_utils.cpp:259-263`)**:
   In `UdpSocket::rcv_thread`, `poll()` checks `else if (ls4_index ... POLLIN) ... else if (ls6_index ... POLLIN)`, always servicing IPv4 before IPv6 and reading up to 64 IPv4 datagrams before re-polling.

## Failure Scenario

1. Dual-stack node `N` calls `bootstrap` with a dual-stack bootstrap hostname or one IPv4 + one IPv6 bootstrap address.
2. Antithesis drops or delays the initial IPv6 `Ping` packet (`t = 0..3s`), while the IPv4 `Ping` succeeds in `5ms`.
3. `dht4` receives a `Pong`, inserts 1 good IPv4 node, transitions `stat4` to `NodeStatus::Connected`, and triggers `Dht::onConnected()` -> `stopBootstrap()`.
4. If the IPv4 peer does not know IPv6 peers (e.g., IPv4-only peer or unpopulated IPv6 table during cluster startup) and the single in-flight IPv6 `Ping` loses its 3 retries (`~22s`), `dht6` drops back to `NodeStatus::Disconnected` and **never retries `bootstrap()`** because `dht4.status != NodeStatus::Disconnected`! `N`'s IPv6 plane remains dead for the lifetime of the process unless `bucketMaintenance`'s `1/38` cross-family coin flip (`src/dht.cpp:2125`) eventually discovers an IPv6 peer from a dual-stack IPv4 neighbor!

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** in both production code and `tests/`.
- **Assertion choice (`Sometimes`)**: Routing convergence is a liveness property. On any dual-stack node provided reachable IPv4 and IPv6 bootstrap peers (including separate single-stack IPv4 and IPv6 bootstrap nodes so cross-family referral coin flips cannot mask bootstrap cancellation), after `ANTITHESIS_STOP_FAULTS`, assert `Sometimes(node.getNodesStats(AF_INET).good_nodes > 0 && node.getNodesStats(AF_INET6).good_nodes > 0, "dual_stack_node_converges_both_ipv4_and_ipv6")`.

## Key Observations & Platform Assumptions

- **Unverified Antithesis platform assumption**: Whether Antithesis's deterministic network fault injector natively injects packet loss/delay on IPv6 container interfaces identically to IPv4 could not be verified locally (`snouty` and external Antithesis docs unavailable). Even if Antithesis only injects faults on IPv4 (or if IPv6 container networking requires explicit Docker Compose `enable_ipv6: true` configuration), testing dual-stack nodes with separate IPv4 and IPv6 bootstrap peers and delayed startup still exercises the `dht.cpp:2268` race!

## Open Questions

- Does the target Antithesis container environment support dual-stack IPv6 container networking and IPv6 fault injection out of the box? `(partial: OpenDHT Dockerfiles build full IPv6 support, but Antithesis hypervisor/network fault-injector IPv6 behavior could not be verified without snouty or external docs)`

### Investigation Log

#### Does `bucketMaintenance` recover a stranded `dht6` plane if IPv4 peers are single-stack vs. dual-stack?

- **Examined:** `src/dht.cpp:2094-2146` (`bucketMaintenance`), `src/dht.cpp:2241-2309` (`onConnected`, `bootstrap`, `stopBootstrap`), `docker/DockerfileNoble`, `docker/DockerfileDhtnode`.
- **Found:** In `bucketMaintenance` (`src/dht.cpp:2118-2127`), if `dht6`'s corresponding bucket has `< TARGET_NODES`, `dht4` maintenance sets `want = WANT4 | WANT6` (`line 2122`)! Thus, if an IPv4 neighbor is *itself* dual-stack with good IPv6 nodes, `dht4`'s `FindNode(WANT4 | WANT6)` can bridge IPv6 referrals into `dht6`. **However**, if IPv4 peers are IPv4-only (or all dual-stack nodes raced identically at startup so *none* populated `dht6`), `FindNode(WANT4 | WANT6)` returns empty `nodes6` everywhere and `dht6` stays permanently `Disconnected` because `Dht::bootstrap()` aborts whenever `dht4.status != Disconnected` (`line 2268`)! Meanwhile, Antithesis's own IPv6 fault-injector support could not be checked locally under offline constraints.
- **Conclusion:** Tagged `(partial: ...)` for the Antithesis environment IPv6 question; the protocol's separate-bootstrap dual-stack stranding scenario is fully confirmed in C++ source.
