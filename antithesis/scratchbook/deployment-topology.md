---
sut_path: .
commit: 441e26c897f071b102ad4a57a99a4cf033608251
updated: 2026-12-03
external_references:
  - path: doc/opendht-core-protocol.md
    why: User-authorized supplemental OpenDHT core protocol RFC draft ("The directory and Gemini's own rfc draft") consulted for candidate protocol behaviors, timers, and state-machine edge cases, independently verified against local source and tests.
---

# Minimal Antithesis Deployment Topology

## Design Rationale & Sizing

OpenDHT is a peer-to-peer Kademlia library with no external database or broker dependencies. The minimal topology that exercises every discovered protocol, caching, crypto, persistence, single/dual-stack, PHT, and REST-proxy property requires **6 containers total** (**5 SUT service containers + 1 workload client container**):

- **Why 5 Kademlia routing/storage peers (`dht-bootstrap`, `dht-node-1`, `dht-node-2`, `dht-node-3`, and `dht-proxy`'s backing `DhtRunner`)?**
  `Dht::LISTEN_NODES` is `4` (`include/opendht/dht.h:88`). Running 5 full DHT peers guarantees that any external subscriber opens `Listen` sockets to **4 distinct remote replicas** (`N1..N4`) while still having at least 1 non-replica peer (`N5`) to exercise XOR-distance replacement, `maintainStorage` handoff (`src/dht.cpp:2164`), and replica-lag divergence in `OpValueCache` (`listener-no-premature-expire-with-live-replicas`) and `Dht::get` (`get-callback-no-seq-regression`). Fewer than 4 storage peers cannot test partial edit propagation across a full `LISTEN_NODES` set; 9+ peers (`> TARGET_NODES = 8`) can be tested in a single optional scale variant or by spinning up short-lived ephemeral `DhtRunner`s inside `workload-driver` when testing the 8-node `onAnnounce` XOR-distance guard (`acked-put-retrievable`).
- **Why zero separate dependency containers?**
  The only external service spoken to by any OpenDHT component is a `gorush`-compatible HTTP JSON push gateway (`POST /api/push`) used by `DhtProxyServer` when `OPENDHT_PUSH_NOTIFICATIONS=ON`. Embedding a lightweight 40-line HTTP push receiver (modeled on `PushGateway` in `tests/test_dhtproxy.cpp:54-156`) directly inside `workload-driver` eliminates an extra container while giving the assertion harness synchronous ground-truth access to delivered push payloads.

---

## Topology Diagram

```text
                       +-------------------------------------------+
                       |             workload-driver               |
                       | (Client: Antithesis SDK, Python/C++       |
                       |  DhtRunner & DhtProxyClient actors, Pht,  |
                       |  single-stack/client-mode/negative peers, |
                       |  embedded Mock Push Gateway :8090)        |
                       +-----+---------------+---------------+-----+
                             | UDP :4222     | HTTP :8080    | HTTP :8090 (push)
                             | (IPv4 & IPv6) | (REST/Listen) | (proxy -> driver)
                             v               v               |
   +---------------+   +-----+---------+   +-+---------------+-----+
   | dht-bootstrap |<->| dht-node-1..3 |<->|       dht-proxy       |
   | (UDP :4222,   |   | (3x containers|   | (DhtRunner UDP :4222  |
   |  is_bootstrap,|   |  UDP :4222,   |   |  + DhtProxyServer     |
   |  persist_path)|   |  quota/TTL)   |   |  HTTP :8080, persist) |
   +---------------+   +---------------+   +-----------------------+
           ^                   ^                       ^
           +-------------------+-----------------------+
                Full-mesh MsgPack/UDP Kademlia overlay
                     (IPv4 + IPv6 dual-stack bridge)
```

---

## Component Inventory

### 1. Dependencies

None as standalone containers. Push gateway traffic (`DhtProxyServer` -> `gorush` JSON `POST`) terminates on port `8090` of `workload-driver`.

### 2. Services (SUT)

All 5 SUT containers share a single multi-stage image adapted directly from `docker/DockerfileDepsNoble` and `docker/DockerfileNoble` (Ubuntu 24.04, CMake + Ninja, `-DOPENDHT_PYTHON=ON -DOPENDHT_C=ON -DOPENDHT_PROXY_SERVER=ON -DOPENDHT_PROXY_CLIENT=ON -DOPENDHT_PUSH_NOTIFICATIONS=ON -DOPENDHT_INDEXATION=ON -DOPENDHT_HTTP=ON -DOPENDHT_TOOLS=ON`, plus `-DOPENDHT_SANITIZE=ON` if supported alongside the Antithesis instrumentation runtime).

Rather than running unmodified interactive `dhtnode`, each SUT container runs a small single-process C++ (or Python Cython) SUT daemon (`opendht-sut-node`) so that **all storage nodes register the same fast-TTL custom `ValueType` (`id = 100`, `expiration = 15s`)** alongside built-in `DEFAULT_TYPES` (`IceCandidates::TYPE` = `60s`, `USER_DATA` = `10m`, `CERTIFICATE_TYPE` = `7d`) and expose optional white-box SUT assertions:

| Container Name | Role | Image Source | Process & Key Config | Network Connections | Replicas | Justification |
| --- | --- | --- | --- | --- | --- | --- |
| `dht-bootstrap` | Service (SUT) | Adapted `docker/DockerfileNoble` | `opendht-sut-node` with `is_bootstrap = true`, dual-stack UDP `:4222`, `persist_path = /var/lib/opendht/state.msgpack`. | Inbound/outbound UDP `:4222` (IPv4 & IPv6) with all SUT nodes and `workload-driver`. | 1 | Exercises `RoutingTable::is_client` depth-6 bucket splitting (`src/routing_table.cpp:208`), DNS hostname bootstrap (`dht-bootstrap:4222`), and `saveState`/`loadState` + token-secret regeneration on static-IP container restart (`token-rotation-recovery-reached`). |
| `dht-node-1` | Service (SUT) | Adapted `docker/DockerfileNoble` | `opendht-sut-node` with `SecureDht` EC/RSA identity, `maintain_storage = true`, `public_stable = false` (`LISTEN_EXPIRE_TIME = 30s`), UDP `:4222`, bootstrapped to `dht-bootstrap:4222`. | Full-mesh UDP `:4222` (IPv4 & IPv6) with all DHT peers and `workload-driver`. | 1 | Standard storage/routing replica #1 for multi-source `OpValueCache` (`LISTEN_NODES = 4`), signed/encrypted storage, and `maintainStorage`. |
| `dht-node-2` | Service (SUT) | Adapted `docker/DockerfileNoble` | Same as `dht-node-1` (distinct identity & `InfoHash`), `persist_path = /var/lib/opendht/state.msgpack`. | Full-mesh UDP `:4222` (IPv4 & IPv6) with all DHT peers and `workload-driver`. | 1 | Standard storage/routing replica #2; persists state to exercise crash/restart durability (`persisted-state-survives-restart`). |
| `dht-node-3` | Service (SUT) | Adapted `docker/DockerfileNoble` | Same as `dht-node-1`, configured with tight quotas (`max_store_size = 64 KiB`, `max_local_store_size = 32 KiB`, `max_store_keys = 128`). | Full-mesh UDP `:4222` (IPv4 & IPv6) with all DHT peers and `workload-driver`. | 1 | Standard storage/routing replica #3; deterministic remote/local quota-eviction pressure node (`storage-accounting-and-quota-bounds`, `listener-no-premature-expire-with-live-replicas`). |
| `dht-proxy` | Service (SUT) | Adapted `docker/DockerfileNoble` | `opendht-sut-node` running `DhtRunner` (UDP `:4222`) + `DhtProxyServer` (HTTP `:8080`, `pushServer = workload-driver:8090`, proxy `persist_path` enabled). | UDP `:4222` to DHT mesh; TCP `:8080` inbound from `workload-driver`; TCP `:8090` outbound push to `workload-driver`. | 1 | Acts simultaneously as Kademlia storage replica #4 (completing `LISTEN_NODES = 4` non-bootstrap peers) and the SUT server for REST/streaming/push proxy properties (`proxy-session-parity-and-thread-safety`). |

### 3. Clients (Workload & Assertions)

| Container Name | Role | Image Source | Process & Template Layout | Network Connections | Replicas | Justification |
| --- | --- | --- | --- | --- | --- | --- |
| `workload-driver` | Client | Same Noble build base + `opendht` Python Cython wheel + Antithesis Python/C++ SDK | Boot entrypoint starts embedded mock push listener (`:8090`), verifies initial reachability of `dht-bootstrap:4222` and `dht-proxy:8080`, emits `lifecycle.setup_complete` **prior to idling**, and hosts `/opt/antithesis/test/v1/opendht/` test commands (`parallel_driver_*`, `eventually_*`, `helper_*` modules). | Outbound/inbound UDP (ephemeral ports, IPv4-only, IPv6-only, and dual-stack sockets) to `dht-* :4222`; outbound HTTP `:8080` to `dht-proxy`; inbound HTTP `:8090` from `dht-proxy`. | 1 | Drives randomized multi-actor DHT workloads (dual-stack, IPv4-only, IPv6-only, `client_mode`, wrong-`NetId`, `SecureDht`, `DhtProxyClient`, `Pht`) and evaluates workload-visible `Always`, `AlwaysOrUnreachable`, `Sometimes`, and `Reachable` assertions. |

---

## Network & SDK Notes

1. **Dual-Stack Docker Networking**: Configure the Antithesis Docker Compose bridge network with both IPv4 and IPv6 subnets (`enable_ipv6: true`) and static container addresses so restarting `dht-bootstrap` or `dht-node-2` preserves `(IP, port)` (immediately exercising `401 UNAUTHORIZED` token flush and `NetworkEngine::blacklist` behavior).
   - *Unverified assumption*: As noted in `property-catalog.md`, whether the Antithesis network fault injector perturbs IPv6 links identically to IPv4 could not be verified locally without `snouty`/external docs.
2. **SDK Selection**:
   - **Workload client (`workload-driver`)**: Python Antithesis SDK (`antithesis` package) driving `opendht` Cython bindings (`python/opendht.pyx`, which exposes `DhtRunner`, `DhtConfig.setBound`/`setProxyInfo`/`persist_path`, `registerType`, `ValueType`, `Identity`, `Value`, `InfoHash`, `Where`, `Select`, `Query`, and `Pht`), supplemented by a small C++ test helper binary (`helper_proxy_cpp`) for C++-only APIs omitted from `python/opendht.pyx` (`DhtRunner::pushNotificationReceived`, `exportValues`/`importValues`, and `ExecutionContext`).
   - **Callback Re-Entrancy Guard**: Because `DhtRunner::dht_thread` holds non-recursive `dht_mtx` across all inline user callbacks (`src/dhtrunner.cpp:217-218`), workload assertion callbacks MUST NOT call `dht_mtx`-locking `DhtRunner` getters (`getNodeInfo`, `getNodesStats`, `getStoreSize`, `exportValues`, `findCertificate`, etc.) or `.get()` on `DhtRunner` futures inline!
   - **SUT services (`dht-*`)**: C++ `opendht-sut-node` binary (required because `NodeConfig::max_store_size`, `max_local_store_size`, and `max_store_keys` are C++-only) linked with the C++ Antithesis SDK (`antithesis_sdk.h`, unverified exact link flags in offline pass) and compile-time `src/` hooks behind an `OPENDHT_ANTITHESIS` CMake option for white-box `Always`, `Unreachable`, and `Reachable` assertions.
3. **Fault Configuration Flags**:
   - Enable **clock jitter** in at least one test configuration to exercise `to_time_t(created)` TTL truncation (`acked-put-retrievable`), ID-only push timestamps (`listener-no-premature-expire-with-live-replicas`), and `asio::system_timer` sensitivity (`proxy-session-parity-and-thread-safety`).
   - Enable **container restart / termination** (keeping `>= 2` storage nodes alive or restarting stopped nodes) to exercise `persisted-state-survives-restart` and `token-rotation-recovery-reached`.
