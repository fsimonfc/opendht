# connecting-state-and-stall-progress — Queued Client Operations Make Progress Across Bootstrap Delays and Worker Stalls

- **Priority:** High
- **Type:** Liveness
- **Primary Assertion:** `Sometimes` (`"queued_client_ops_complete_after_connecting_and_worker_stalls"`)
- **Surfaced by Focuses:** Focus 2 (Concurrency), Focus 5 (Resource Boundaries), Focus 8 (Lifecycle Transitions)

## Evidence Trail & Relevant Code Paths

Two design choices in `DhtRunner::loop_()` (`src/dhtrunner.cpp:670-732`) can stall or silently discard work under Antithesis fault injection (packet delay/loss and CPU pauses):

1. **`pending_ops` Starvation While `NodeStatus::Connecting` (`src/dhtrunner.cpp:676-684`)**:
   ```cpp
   auto status = std::max(s4, s6);
   if (not pending_ops.empty() and status != NodeStatus::Connecting) {
       ...
   }
   ```
   Look carefully at that condition (`status != NodeStatus::Connecting`):
   - When `status == Disconnected`, `pending_ops` **DOES** drain (allowing local-only ops or immediate completion)!
   - When `status == Connected`, `pending_ops` **DOES** drain!
   - When `status == Connecting` (`pending_pings > 0`, `bootstrap_pending`, or routing buckets contain only `Dubious` nodes and zero `Good` nodes, `src/dht.cpp:54-64`), **`pending_ops` (`get`, `put`, `listen`, `cancelListen`, `cancelPut`) is completely frozen**!
   - If a node loses connectivity to its good nodes (`reply_time` ages or peers expire leaving dubious nodes, or bootstrap DNS/pings repeatedly hang/retry), **even local `cancelListen` / `cancelPut` and local-storage `get` calls sit frozen in `pending_ops` indefinitely** (meanwhile `pending_ops` itself has **no size cap**, growing unboundedly in memory)!
2. **Silent 650 ms Inbound Packet Queue Drop + Synchronous Blocking on `dht_thread` (`src/dhtrunner.cpp:693-702`, `src/dht.cpp:2282`)**:
   - `DhtRunner::loop_()` pops packets from `rcv` and drops every packet where `now - pkt.received > RX_QUEUE_MAX_DELAY (650ms)` (`"Dropping packet(s):Wait queue too long"`).
   - Meanwhile, `Dht::bootstrap()` calls **`SockAddr::resolve(host, service)` (`getaddrinfo`, `src/dht.cpp:2282`) synchronously on `dht_thread`**! Under DNS packet loss (`getaddrinfo` default 5-second timeout!) or an Antithesis 700 ms CPU pause / heavy 4096-bit RSA crypto burst on `dht_thread`, `dht_thread` stalls `> 650ms` and **throws away every inbound UDP reply (`Pong`, `GetValues`, `ValueData` fragments) that arrived during the stall** — ironically including the very `Pong` needed to exit `NodeStatus::Connecting`!

## Failure Scenario

1. Node `A` bootstraps by hostname (or IP) while Antithesis injects a 1-second DNS/CPU pause and 30% packet loss, while client threads issue `put`, `get`, and `listen` calls.
2. `A` enters `NodeStatus::Connecting`; client ops accumulate in `pending_ops`.
3. A `> 650ms` stall on `dht_thread` drops the arriving `Pong`, extending `Connecting` across multiple retry cycles (`~22s`), or leaving buckets with only dubious nodes.
4. Once faults subside (`ANTITHESIS_STOP_FAULTS`), every queued `get` and `put` must eventually drain from `pending_ops` and fire its completion callback rather than stranding futures forever.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** in both production code and `tests/`.
- **Workload-side instrumentation**:
  Issue `get`/`put` operations *before* and *during* bootstrap, network partitions, and CPU throttling (including hostname-based `bootstrap("dht-bootstrap", "4222")` to exercise `getaddrinfo`). After `ANTITHESIS_STOP_FAULTS`, assert `Sometimes(all_submitted_ops_invoked_done_callback, "queued_client_ops_complete_after_connecting_and_worker_stalls")`.

## Key Observations

- Bootstrapping by container hostname (e.g., `"opendht-bootstrap"`) rather than raw IP literal in at least one node of `deployment-topology.md` is essential to exercise `DhtRunner::bootstrap(host, service)` (`ThreadPool::io()`) **and** `Dht::bootstrap()`'s synchronous `SockAddr::resolve` (`src/dht.cpp:2282`)!

## Open Questions

- None

### Investigation Log

#### Why are there two different DNS resolution paths in `DhtRunner::bootstrap` vs. `Dht::bootstrap`?

- **Examined:** `src/dhtrunner.cpp:427-460` (`DhtRunner::bootstrap(host, service)`), `src/dht.cpp:2261-2302` (`Dht::bootstrap()`, `addBootstrap`).
- **Found:** `DhtRunner::bootstrap(host, service)` resolves asynchronously on `ThreadPool::io()` (`dhtrunner.cpp:436`) and pings resolved addresses; **however**, when `Config` or `SecureDht` / `Dht::addBootstrap(host, service)` registers `(host, service)` strings into `Dht::bootstrap_nodes` (for example via `dhtnode -b <host>` if passed via config or retry loop), `Dht::bootstrap()` (`src/dht.cpp:2282`) calls synchronous `SockAddr::resolve` directly on `dht_thread` on every backoff retry (`10s, 20s, 40s...`)!
- **Conclusion:** Both paths verified; hostname bootstrap under DNS delay directly tests `RX_QUEUE_MAX_DELAY` packet-drop recovery.
