# routing-table-excludes-clients-and-wrong-network — Routing Buckets Never Contain Client-Mode Nodes or Cross-Network Peers

- **Priority:** Medium
- **Type:** Safety
- **Primary Assertion:** `Always` (`"routing_buckets_exclude_clients_self_and_wrong_netid"`)
- **Surfaced by Focuses:** Focus 4 (Protocol Contracts), Focus 6 (Security Boundaries), Focus 10 (Version Compatibility)

## Evidence Trail & Relevant Code Paths

OpenDHT distinguishes full routing/storage DHT nodes from mobile/ephemeral `client_mode` (`"cl"` wire flag -> `ParsedMessage::is_client`, `src/parsed_message.h:49, 250`) and isolates distinct logical networks via `NetId` (`"n"` wire key -> `config.network`, `src/network_engine.cpp:504-508`).

Client-mode nodes are never supposed to enter Kademlia routing buckets (`RoutingTable`), because routing queries/announces to ephemeral/NATed mobile clients degrades search convergence and leaks traffic:
1. In `NetworkEngine::process` (`src/network_engine.cpp:644-649`), for `Error`, `Reply`, `Ping`, `FindNode`, `GetValues`, `AnnounceValue`, `Refresh`, and `Listen`, `NetworkEngine` explicitly guards routing insertion with:
   ```cpp
   if (not node->isClient())
       onNewNode(node, 2); // or confirm = 1 for queries
   ```
2. **Bypass via `MessageType::ValueUpdate` (`src/network_engine.cpp:631-637`)**:
   Look at `case ParsedMessage::Type::ValueUpdate:` right above line `644`:
   ```cpp
   case ParsedMessage::Type::ValueUpdate: {
       auto node = insertNode(msg->id, from);
       node->setClient(msg->is_client);
       onNewNode(node, 2);
       ...
   ```
   `onNewNode(node, 2)` is called **unconditionally without `if (not node->isClient())`**! And inside `Dht::onNewNode` (`src/dht.cpp:2602-2620`), `b->insert(node, confirm, ...)` also does **not** check `node->isClient()`! Any peer sending a `ValueUpdate` (`"y":"u"` or `"q":"update"`) with `"cl": true` is inserted directly into `dht4.buckets` / `dht6.buckets` with `confirm = 2` (good/confirmed status) and subsequently advertised to the entire network in `FindNode` / `GetValues` `nodes4`/`nodes6` referrals!
3. **Self-ID and Address-Family invariants (`src/dht.cpp:2605`, `src/routing_table.cpp`)**:
   `Dht::onNewNode` checks `if (node->id == myid) return;`, and `Bucket::insert` requires matching `sa_family_t`.

## Failure Scenario

1. A node running with `client_mode = true` (`is_client = true`) acts as a storage/listener endpoint (e.g., a client-mode node holding local values pushed to a remote listener, or a legacy/crafted `ValueUpdate` packet with `"cl": true`), or a node on `NetId = 2` sends packets to a node on `NetId = 1`.
2. `NetworkEngine::process` handles `ValueUpdate`, sets `node->setClient(true)`, and inserts `node` into `RoutingTable` with `confirm = 2`.
3. `onFindNode` (`src/dht.cpp:2548-2556`) propagates the client node across other peers' routing tables (`deserializeNodes` creates `Node` with `is_client = false` by default!), polluting Kademlia buckets cluster-wide.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** in both production code and `tests/`.
- **SUT-side instrumentation (primary)**:
  In `Dht::expire()` / `Dht::onNewNode()` (or a periodic white-box inspector), iterate every `Bucket` in `dht4.buckets` and `dht6.buckets` (checking both `b.nodes` and `b.cached`) and assert `Always(!n->isClient() && n->id != myid && n->getFamily() == b.af, "routing_buckets_exclude_clients_self_and_wrong_netid")`.
- **Workload-side instrumentation**:
  Include at least one `client_mode = true` node and one mismatched-`NetId` (`network = 99`) noisy node in the topology; assert that the mismatched-`NetId` node's `InfoHash` never appears in `exportNodes()` or `getRoutingTablesLog()` of `network = 0` nodes (`Always`).

## Open Questions

- None

### Investigation Log

#### Does `Dht::onNewNode` or `Bucket::insert` filter out `node->isClient()` downstream of `NetworkEngine::process`?

- **Examined:** `src/network_engine.cpp:631-650`, `src/dht.cpp:2602-2620`, `src/routing_table.cpp:175-260`, `include/opendht/routing_table.h:35-90`.
- **Found:** Neither `Dht::onNewNode` nor `RoutingTable` / `Bucket` ever calls `node->isClient()`! Note that `RoutingTable::is_client` (`routing_table.h:131`) is a table-level flag set to `config.is_bootstrap` (`dht.cpp:2034, 2038`) controlling bucket-splitting depth (`depth < 6`), completely unrelated to `Node::isClient()`. Thus `NetworkEngine::process:635` unconditionally inserts `is_client == true` senders of `ValueUpdate` into Kademlia buckets!
- **Conclusion:** Confirmed primary-source defect; zero open questions remain.
