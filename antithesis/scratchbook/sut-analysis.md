---
sut_path: .
commit: 441e26c897f071b102ad4a57a99a4cf033608251
updated: 2026-12-03
external_references:
  - path: doc/opendht-core-protocol.md
    why: User-authorized supplemental OpenDHT core protocol RFC draft ("The directory and Gemini's own rfc draft") consulted for candidate protocol behaviors, timers, and state-machine edge cases, independently verified against local source and tests.
---

# OpenDHT System Under Test (SUT) Analysis

## 1. System Overview

**OpenDHT** (`libopendht`) is a C++17 (CMake) / C++20 (Meson) distributed Kademlia-like key-value store library with asynchronous and blocking client APIs, value persistence/expiration, real-time publish/subscribe (`listen`), GnuTLS/Nettle cryptographic value signing and encryption (`SecureDht`), prefix-trie secondary indexing (`indexation::Pht`), multicast local peer discovery (`PeerDiscovery`), and an optional HTTP/REST + push-notification proxy tier (`DhtProxyServer` / `DhtProxyClient`).

- **Core Languages & Bindings**: C++17/20 core (`src/`, `include/opendht/`), optional C bindings (`c/`, `OPENDHT_C`), optional Python 3 Cython bindings (`python/`, `OPENDHT_PYTHON`), CLI binaries (`tools/dhtnode.cpp`, `dhtchat.cpp`, `dhtscanner.cpp`, `perftest.cpp`).
- **Core Dependencies**: `gnutls` (>= 3.3, X.509 certificates, RSA/ECDSA signatures, public-key encryption), `nettle` (>= 2.4, AES-GCM, HMAC-SHA256), `msgpack-cxx` (>= 1.2, wire and persistence serialization), `fmt` (>= 9.0), `asio` (standalone header-only, used by HTTP/proxy and multicast discovery), `argon2` (password key stretching). Optional proxy/HTTP features add `jsoncpp`, `llhttp`, `restinio`, and `openssl` (TLS + OCSP).
- **Network Transport**: Custom MsgPack-RPC over raw IPv4 and IPv6 UDP sockets (`UdpSocket` + `NetworkEngine`), plus optional HTTP/1.1 & TLS 1.3 TCP endpoints (`DhtProxyServer` / `DhtProxyClient`) and UDP multicast (`PeerDiscovery`).

---

## 2. Architecture & Component Map

OpenDHT is structured as a strict layered stack inside a single process, with optional HTTP proxy indirection across processes:

```text
Application / CLI (dhtnode) / C API / Python Bindings / DhtProxyServer (RESTinio TCP)
  │
  ▼
DhtRunner (src/dhtrunner.cpp) ── Thread-safe facade, worker loop (`dht_thread`), op queues
  │
  ├──► SecureDht (src/securedht.cpp) ── Certificate cache, RSA/EC signing, AES-GCM/PK encryption
  │      │
  │      ├──► Dht (src/dht.cpp, src/search.h) ── Dual-stack Kademlia (`dht4`, `dht6`), Storage, Searches
  │      │      ├── RoutingTable & Bucket (src/routing_table.cpp) + NodeCache & Node (src/node_cache.cpp, src/node.cpp)
  │      │      ├── Storage & StorageBucket (src/storage.h) ── In-memory KV store, per-IP & local byte quotas
  │      │      ├── Search / SearchNode (src/search.h) + ValueCache (src/value_cache.h) + OpValueCache / SearchCache (src/op_cache.cpp)
  │      │      └── NetworkEngine (src/network_engine.cpp, src/parsed_message.h) ── MsgPack RPC, retries, rate limits, fragmentation
  │      │            └── UdpSocket (src/network_utils.cpp) ── Dual-socket (`s4`, `s6`) `poll()` RX thread (`rcv_thread`)
  │      │
  │      └──► DhtProxyClient (src/dht_proxy_client.cpp, src/http.cpp) ── Alternate `DhtInterface` over HTTP/TLS to DhtProxyServer
  │
  ├──► PeerDiscovery (src/peer_discovery.cpp) ── Optional IPv4/IPv6 UDP multicast LAN discovery
  └──► indexation::Pht (src/indexation/pht.cpp) ── Prefix Hash Table trie layered over `DhtRunner::get`/`put`
```

### Key Architectural Separations
1. **Independent Dual-Stack Kademlia Planes (`dht4` and `dht6`)**: `Dht` maintains two separate `Kad` instances (`src/dht.h:355`, `src/dht.cpp:40-65`), each with its own `RoutingTable` (`buckets`) and `std::map<InfoHash, Sp<Search>> searches`, while sharing a single 160-bit `myid` (`InfoHash`), a single `Scheduler`, a single `store` (`std::map<InfoHash, Storage>`), and a single `NetworkEngine`.
2. **Swappable Backend (`DhtInterface`)**: `SecureDht` wraps a `std::unique_ptr<DhtInterface> dht_` (`include/opendht/securedht.h:269`), which is either a native UDP `Dht` instance or an HTTP `DhtProxyClient` instance. `DhtRunner::enableProxy(bool)` (`src/dhtrunner.cpp:995-1025`) swaps `dht_` dynamically at runtime.
3. **Three-Tier Listener Caching**:
   - **Per-peer `ValueCache`** (`src/value_cache.h`, owned by `SearchNode::CachedListenStatus`): Tracks values reported by one remote storage node for one `Query`, applying a `2 * expiration` local safety horizon while synced (`value_cache.h:155, 240`) and reverting to `1 * expiration` on unsync (`value_cache.h:119-128`).
   - **Per-query `OpValueCache`** (`src/op_cache.h/.cpp`, owned by `OpCache` inside `SearchCache` and also wrapping `Dht::listen` at `src/dht.cpp:1049`): Deduplicates and reference-counts (`refCount`) values across up to `LISTEN_NODES` (`4`) remote peers per family and across `{local, IPv4, IPv6}` streams, filtering stale `seq` edits/expirations.
   - **Per-search `SearchCache`** (`src/op_cache.h:187-273`, owned by `Dht::Search` and `DhtProxyClient::ProxySearch`): Shares active `OpCache` subscriptions across overlapping local `listen` and `get` calls and retains upstream listeners for **`OP_MARGIN = 60s`** after the last local `cancelListen` (`op_cache.h:20, 129-144`) so repeated `get`/`listen` calls hit warm cache.

---

## 3. Key Protocols & State Machines

### 3.1 Wire Protocol & Fragmentation (`NetworkEngine` / `ParsedMessage`)
- **Serialization**: MsgPack maps over UDP (`src/parsed_message.h:18-55`, `202-452`). Top-level `"y"` distinguishes `"q"` (query: `ping`, `find`, `get`, `listen`, `put`, `refresh`, `update`), `"r"` (reply), `"e"` (error `[code, msg]`), `"u"` (legacy `ve=0` listener push), and `"p"` (fragmented `ValueData` chunk).
- **Network Isolation**: Top-level `"n"` (`NetId`, `uint32_t`, default `0`); `NetworkEngine::processMessage` silently drops packets whose `msg->network != config.network` (`src/network_engine.cpp:504-508`).
- **Transaction & Socket IDs**: 32-bit `Tid` (`uint32_t`). Each `Node` increments a per-peer counter `transaction_id` (wrapping `0 -> 1`, `src/node.h:158-163`, `src/node.cpp:122-127`) shared between one-shot requests (`Node::requests_`) and persistent listener sockets (`Node::sockets_`). Anonymous bootstrap pings (`!node->id`) are stored in `NetworkEngine::requests` keyed by `tid` alone (`src/network_engine.cpp:419-420`, `651-656`).
- **Large Value Fragmentation**: When serialized values exceed `MAX_PACKET_VALUE_SIZE` (`600` bytes, `include/opendht/network_engine.h:491`; up to `MAX_MESSAGE_VALUE_SIZE = 56 KiB` total per batch), the header packet lists integer byte lengths in `"values"` (ignoring entries `> MAX_VALUE_SIZE + 32 = 65568`, `src/parsed_message.h:373-376`), followed by unacknowledged `"y":"p"` `ValueData` chunks of `MTU = 1280` bytes (`src/network_engine.cpp:1111-1142`). Out-of-order fragments arriving before their header are buffered up to `RX_MAX_EARLY_PARTS = 98` (`RX_MAX_EARLY_BYTES / MTU + 2`) and `RX_MAX_EARLY_BYTES = 56 KiB + 64 KiB + 32` (`include/opendht/network_engine.h:490-494`, `src/network_engine.cpp:535-555`), subject to `RX_TIMEOUT = 3s` inter-part idle timeout and `RX_MAX_PACKET_TIME = 10s` total assembly timeout (`include/opendht/network_engine.h:483-485`, `src/network_engine.cpp:1688-1699`). *(Note: the supplemental RFC draft cited `MAX_PACKET_VALUE_SIZE = 1024` and `RX_MAX_EARLY_PARTS = 64`; primary header inspection corrected these to `600` and `98`.)*
- **Request Retries**: `NetworkEngine::requestStep` (`src/network_engine.cpp:376-412`) retries up to `Request::MAX_ATTEMPT_COUNT = 3` times (`src/request.h:35`), doubling `attempt_duration` from initial `Node::MAX_RESPONSE_TIME = 3s` plus `[0, 750ms]` random jitter on each retry (`3s`, `~6.3s`, `~13s`, total `~22s`). After `attempt_count == 1` fails to receive a reply within the first `~3s` window, `on_expired(req, false)` marks the `SearchNode` as `candidate = true` (`src/dht.cpp:498-505`); exhausting 3 attempts calls `node.setExpired()`, clearing **all** `requests_` and `sockets_` on that `Node` (`src/node.cpp:111-118`).

### 3.2 Node Health, Routing Table, & Bootstrap Lifecycle
- **`Node` States (`include/opendht/node.h:61-105`, `src/node.cpp:35-39`)**:
  - **Good**: `!expired_ && reply_time >= now - 120min (NODE_GOOD_TIME) && time >= now - 10min (NODE_EXPIRE_TIME)`.
  - **Dubious**: `!expired_` and not Good.
  - **Expired**: `expired_ == true` (set on 3 failed request attempts, unroutable socket send error, blacklist, or shutdown). Removable from `Search::nodes` once `now >= time + 10min` (`node.h:99`).
- **`RoutingTable` (`src/routing_table.cpp`)**: Binary prefix trie over the 160-bit ID space; buckets hold up to `TARGET_NODES = 8` non-client nodes plus 1 `cached` replacement candidate. Standard nodes split only the bucket containing `myid` (`mybucket`); bootstrap-configured nodes (`is_client = config.is_bootstrap`, `src/dht.cpp:1772, 1776`) additionally split buckets up to depth `< 6` (`src/routing_table.cpp:208`).
- **`NodeStatus` & Dual-Stack Bootstrap (`src/dht.cpp:35-65, 2241-2308`)**:
  - Each `Kad` (`dht4`, `dht6`) computes `Connected` (>= 1 good bucket node), `Connecting` (dubious bucket nodes, `pending_pings > 0`, or `bootstrap_pending`), or `Disconnected`.
  - Overall `DhtRunner` status is `std::max(status4, status6)`.
  - **Verified Anomaly**: As soon as *either* `dht4` or `dht6` transitions to `Connected`, `Dht::updateStatus` invokes `onConnected()` -> `stopBootstrap()`, cancelling `bootstrapJob` (`src/dht.cpp:46-48, 2243, 2304-2309`). And `Dht::bootstrap()` immediately aborts (`if (dht4.status != Disconnected || dht6.status != Disconnected) { bootstrapJob.reset(); return; }`, `src/dht.cpp:2268-2276`). Thus, if IPv4 connects before IPv6 bootstrap resolves/replies and IPv4 peers have no IPv6 referrals, IPv6 remains permanently stranded in `Disconnected`.

### 3.3 Iterative `Search`, `Get`, Pagination, `Announce`, & `Listen`
- **`Search` Convergence (`src/search.h`, `src/dht.cpp:809-907`)**:
  - Maintains up to `SEARCH_NODES = 20` non-bad nodes sorted by XOR distance to `sr->id` (`src/search.h:689-767`), sending up to `MAX_REQUESTED_SEARCH_NODES = 4` concurrent `find_node`/`get` requests (`include/opendht/dht.h:89`, `src/dht.cpp:559, 895`).
  - `isSynced(now)` is true once the closest `up to TARGET_NODES (8)` non-bad nodes all have a non-empty `token` and `last_get_reply >= now - 10min` (`src/search.h:146-149, 770-782`).
  - **Pre-synced early execution**: When `syncLevel(now) > 1` (`preSynced`), `searchStep` already begins `listen` and `announce` against the first `syncLevel - 1` synced nodes before full 8-node convergence (`src/dht.cpp:817-820, 880-893`).
- **Paginated `Get` (`src/dht.cpp:508-555, 595-607`)**:
  - Any `Dht::get` without an explicit `Select` projection uses `paginate()`: it first sends `SELECT id WHERE ...` (`select_q`), then issues an individual `GetValues(WHERE id = vid)` per returned `Value::Id`.
  - Note wire typo: `KEY_REQ_FIELDS = "fileds"sv` (`src/parsed_message.h:48`) — consistent between OpenDHT sender and receiver, so internal OpenDHT nodes interoperate, though any external spec reader must account for `"fileds"`.
- **One-Shot vs. Permanent `Put` (`src/dht.cpp:618-747, 1098-1148`)**:
  - `Dht::put` stores locally via `storageStore` (clamping `created = std::min(now, created)`) and announces to both `AF_INET` and `AF_INET6`.
  - One-shot `put` (`permanent = false`) sends `AnnounceValue` directly to synced nodes with `"c": to_time_t(created)` (if `created < now`) and completes once `isAnnounced(vid)` holds across the top `<= 8` non-bad nodes (`src/search.h:654-682, 811-824`), then erases the `Announce` entry.
  - Permanent `put` (`permanent = true`) first probes each synced node with `SELECT id, seq`, then:
    - Sends `AnnounceValue` (without `"c"`, so remote stores for `getType(type).expiration` from receipt) if missing or `remote_seq < local_seq`;
    - Sends `Refresh` (`"q":"refresh"`) if already present with `remote_seq >= local_seq`, falling back to `AnnounceValue` on `Error 404` (`NOT_FOUND`, `src/dht.cpp:685-709`), and schedules re-probe at `now + expiration - REANNOUNCE_MARGIN (10s)`.
- **`Listen` (`src/dht.cpp:749-805, 1022-1096`)**:
  - Sends `Listen` (`ve = 1`) to the top `LISTEN_NODES = 4` synced nodes per active family, opening a `Node::Socket` (`sid`) and scheduling refresh at `reply_time + listen_expire - 10s` (`LISTEN_EXPIRE_TIME = 30s`, or `LISTEN_EXPIRE_TIME_PUBLIC = 300s` when `public_stable = true`).
  - Storage nodes push updates via `UpdateValue` (`ve = 1`, `"y":"q", "q":"update"`) carrying new `"values"`, `"re"` (refreshed IDs), or `"exp"` (expired IDs), acknowledged with `Reply`.

### 3.4 Cryptographic Layer (`SecureDht`)
- **Identity Publication**: When `SecureDht` starts with an `Identity` (`PrivateKey` + `Certificate`), it registers local certificates in `nodesCertificates_` and uses `addOnConnected` to permanently `put` its `CERTIFICATE_TYPE` (`id = 8, expiration = 7 days`) at `InfoHash::get(cert_long_id)` (`src/securedht.cpp:40-49, 103-112`).
- **`putSigned` (`src/securedht.cpp:348-395`)**: Forces `val->id >= 1`, then issues a network `get(hash, IdFilter(val->id), Where().id(val->id))` to discover any prior signed version owned by `getId()`, setting `val->seq = max_found_seq + 1` before calling `sign(*val)` and `dht_->put(...)`.
- **`putEncrypted` (`src/securedht.cpp:398-446`)**: Looks up recipient's `PublicKey` (in local cache or via `findCertificate` DHT `get`), encrypts serialized payload + signature (`encrypt(*val, to)`), and puts the ciphertext blob. Inbound `getCallbackFilter` (`src/securedht.cpp:251-285`) transparently decrypts values addressed to `getId()` and verifies signatures on cleartext signed values.

### 3.5 Prefix Hash Table (`indexation::Pht`)
- Linearizes multi-attribute keys onto a z-order bit prefix (`Pht::zcurve`, `src/indexation/pht.cpp:393-436`), binary-searches prefix lengths via parallel `dht_->get(p.getPrefix(mid).hash())` and `dht_->get(p.getPrefix(mid+1).hash())` looking for `canary_` (`"<name>.pht"`) markers (`src/indexation/pht.cpp:136-288`), caches leaf prefixes in `Pht::Cache`, and splits leaf nodes once entries reach `MAX_NODE_ENTRY_COUNT = 16` (`include/opendht/indexation/pht.h:158`, `src/indexation/pht.cpp:378-383`).

---

## 4. Claimed Guarantees vs. Source-Verified Reality

Per Antithesis research discipline, documentation/API/comment claims are treated as **testable hypotheses**, never established facts. Source inspection already reveals substantial gaps between claimed and actual behavior:

| Claimed Guarantee (API / Comments / RFC Draft) | Source-Verified Behavior |
| --- | --- |
| `put` `DoneCallback(true, nodes)` indicates the value was stored on target replica nodes (`include/opendht/dhtrunner.h:221-230`). | **Contradicted under policy/quota/distance rejection**: `NetworkEngine::process` (`src/network_engine.cpp:765-774`) unconditionally replies `sendValueAnnounced(from, tid, v->id)` for every `AnnounceValue` that does not throw `DhtProtocolException` — even when `Dht::onAnnounce` (`src/dht.cpp:2777-2833`) drops the value due to target-distance check, `storePolicy` / `editPolicy` rejection, per-key `Storage::MAX_VALUES` (`65536`, `src/storage.h:97, 250`), `max_store_keys`, or immediate `expireStore()` quota eviction! |
| `Refresh` returns `404 NOT_FOUND` when the refreshed value has expired so the announcer falls back to full `AnnounceValue` (`src/dht.cpp:685-709, 2847-2860`). | **Partially broken when key `h` remains non-empty**: `Dht::storageRefresh(id, vid)` (`src/dht.cpp:2863-2893`) returns `true` whenever `store.find(id) != store.end()` — **ignoring** that `s->second.refresh(...)` returned `{nullptr, min}` because `vid` itself already expired while another value or listener kept `store[id]` alive! Worse, `storageRefresh` even broadcasts `tellListenerRefreshed(..., {vid})` to remote listeners *before* checking whether `vid` exists (`src/dht.cpp:2870-2884`)! |
| `Dht::listen` works on IPv4, IPv6, or dual-stack nodes (`include/opendht/dhtrunner.h:290-305`, `src/dht.cpp:1040-1071`). | **Broken on single-stack sockets**: `Dht::listen` (`src/dht.cpp:1063-1068`) computes `token4 = listenTo(AF_INET)` and `token6 = token4 == 0 ? 0 : listenTo(AF_INET6)`, then if `token6 == 0` cancels `tokenlocal` and returns `0` **without cancelling `token4`**. On any IPv4-only socket (`s6 == -1`) or IPv6-only socket (`s4 == -1`), `Dht::listen` always returns token `0` and (on IPv4-only) leaks an uncancellable listener inside `dht4.searches`! |
| `OpValueCache` keeps a listened value alive until *all* holding sources expire it, and edits update the value cleanly (`src/op_cache.h:35-65`, `tests/test_opcache.cpp:74-135`). | **Premature false-expiration gap under partial edit propagation**: In `OpValueCache::onValuesAdded` (`src/op_cache.cpp:20-26`), an edit (`v2.seq > v1.seq`) resets `stored.refCount = 1`. If peers `N2, N3, N4` still hold live `v1` (having missed `v2`) and peer `N1` (the sole holder of `v2`) subsequently expires or disconnects, `OpValueCache::onValuesExpired({v2})` decrements `refCount` `1 -> 0`, erases `vid`, and fires `expired = true` to the user — even though `N2, N3, N4` still hold `vid` (`v1`) and only send `refreshed_values` (never re-adding `v1`)! |
| `maintainStorage` replicates stored values to closer nodes before discarding local copies (`src/dht.cpp:2168-2198`). | **Unverified-replication local wipe**: When both `AF_INET` and `AF_INET6` have non-empty routing tables whose 8th closest good node is closer to `h` than `myid` (`!want4 && !want6`), `maintainStorage` (`src/dht.cpp:2189-2195`) **immediately calls `storage.second.clear(h)` synchronously** before any async `announce(...)` completes — and skips announcing values with `< 10min` remaining TTL (`MAX_STORAGE_MAINTENANCE_EXPIRE_TIME`) while still wiping them locally! Furthermore, `clear()` bypasses `storageRemoved`, so local/remote listeners are not notified of the wiped values (`src/storage.h:269-280`)! |
| `ExecutionContext::stop()` prevents pending queued tasks from running and waits for ongoing tasks (`include/opendht/thread_pool.h:122-160`). | **Three concurrency bugs in `ExecutionContext::SharedState`**: (1) `destroy(wait=false)` waits for `ongoingTasks == 0` *before* setting `destroyed = true` (`thread_pool.h:133-137`), allowing already-queued `pendingTasks` to start and run during `stop()`; (2) `run()` increments `ongoingTasks++` and returns early if `destroyed` (`thread_pool.h:145-149`) **without decrementing `ongoingTasks--`**; (3) an exception in `task()` skips `ongoingTasks--` and `cv.notify_all()`, hanging `~ExecutionContext()` forever. |

---

## 5. Concurrency & Threading Model

### Thread Inventory
1. **Caller / Application Threads**: Invoke `DhtRunner` public methods (`get`, `put`, `listen`, `cancelListen`, `cancelPut`, `bootstrap`, `connectivityChanged`, `shutdown`, `join`, `enableProxy`).
2. **`DhtRunner::dht_thread`** (`src/dhtrunner.cpp:225-248, 670-750`): Single event-loop thread executing `Dht::periodic(...)`, draining `pending_ops_prio` and `pending_ops`, and invoking user completion/value callbacks (unless `Context.rng` / custom logger or proxy callbacks are involved).
3. **`UdpSocket::rcv_thread`** (`src/network_utils.cpp:235-351`): Polls `stop_readfd`, `s4`, and `s6`, batch-reading up to 64 UDP datagrams per poll wakeup (`network_utils.cpp:265`) and pushing `ReceivedPacket` nodes onto `DhtRunner::rcv` under `sock_mtx`.
4. **`ThreadPool::computation()` & `ThreadPool::io()`** (`src/thread_pool.cpp:15-106`): Process-global singleton dynamic worker pools (`maxThreads = hardware_concurrency` for computation, `64` for I/O; idle thread timeout `3min`). Used by `DhtRunner::bootstrap(host, service)` async DNS, `SecureDht` async crypto generation/signing/encryption tasks (where offloaded), and tests/tools.
5. **Optional `DhtProxyServer::serverThread_`** (`src/dht_proxy_server.cpp:365-380`) & **`DhtProxyClient::httpClientThread_`** (`src/dht_proxy_client.cpp:142-155`): Dedicated `asio::io_context` threads for RESTinio HTTP/TLS serving, push notifications, and proxy client requests.
6. **Optional `PeerDiscovery` `ioContext_` thread** (`src/peer_discovery.cpp:290-315`): Dedicated Asio UDP multicast thread when no external `io_context` is passed.

### Synchronization & Identified Concurrency Hazards
- **650 ms Inbound Queue Drop (`RX_QUEUE_MAX_DELAY`, `include/opendht/network_utils.h:37`, `src/dhtrunner.cpp:693-702`)**: `DhtRunner::loop_()` measures `clock::now() - pkt.received` when popping `rcv` and **silently drops** any packet older than `650 ms`. Because `dht_thread` executes `Dht::periodic`, synchronous `getaddrinfo` inside `Dht::bootstrap()` (`src/dht.cpp:2282`), GnuTLS signature verification/decryption on inbound values, and user callbacks inline on `dht_thread`, any CPU pause or callback stall >650 ms causes mass silent loss of already-received UDP replies and fragments!
- **Lock-Join Deadlock & Socket FD Data Race in `UdpSocket` (`src/network_utils.cpp:150-185, 259-315`, `include/opendht/network_utils.h:109`)**:
  - `UdpSocket::sendTo` reads non-atomic `int s4, s6` without holding `UdpSocket::lock`, racing with `openSockets()`/`stop()` rebinding/closing `s4`/`s6`.
  - When `sendto()` returns `EPIPE`, `ENOTCONN`, or `ECONNRESET` (`src/network_utils.cpp:178-183`), `sendTo` acquires `std::lock_guard lk(lock)` on `dht_thread` and calls `openSockets()`, which calls `stop()` and **`rcv_thread.join()` while holding `lock`**. Concurrently, `rcv_thread` calls `onReceived(...)` (`network_utils.h:109`), which also acquires `std::lock_guard lk(lock)` -> **classic ABBA thread-join deadlock**! Even if `rcv_thread` exits cleanly, line 182 recursively calls `sendTo(...)` while still holding non-recursive `std::mutex lock` -> **guaranteed self-deadlock**!
- **IPv4 Poll Starvation over IPv6 (`src/network_utils.cpp:259-263`)**: `rcv_thread` uses `if (stop) ... else if (fds[ls4_index].revents & POLLIN) ... else if (fds[ls6_index].revents & POLLIN)`. Sustained IPv4 traffic prevents `ls6` from ever being serviced!
- **Data Race on `DhtRunner::statusCbs` (`include/opendht/dhtrunner.h:471`, `src/dhtrunner.cpp:735`)**: `setOnStatusChanged` appends to `statusCbs` without locking `dht_mtx`, racing with `dht_thread` iterating `statusCbs`.
- **Operation Starvation in `NodeStatus::Connecting` (`src/dhtrunner.cpp:676-684`)**: `pending_ops` (`get`, `put`, `listen`, `cancelListen`, `cancelPut`) are NOT drained while `status == NodeStatus::Connecting`! Only `pending_ops_prio` (`bootstrap`, `insertNode`, `connectivityChanged`, `shutdown`, etc.) run during `Connecting`. If bootstrap pings hang or dubious nodes keep status in `Connecting`, all application operations stall indefinitely.
- **`cancelPut` Shutdown Barrier Bypass (`src/dhtrunner.cpp:855-867`)**: Unlike `get`/`put`/`listen`/`cancelListen`, `DhtRunner::cancelPut` neither checks `running != State::Running` nor increments `ongoing_ops`, allowing `cancelPut` lambdas to enqueue during/after `shutdown()`.

---

## 6. Clocks, Timers, & Failure Modes

### Steady Clock vs. Wall Clock (`system_clock`) Hazards
- **Core `Scheduler` (`include/opendht/scheduler.h`, `include/opendht/utils.h:42-45`)**: Uses `dht::clock = std::chrono::steady_clock` cached via `scheduler.syncTime()`.
- **Wire `"c"` Creation Timestamp (`src/network_engine.cpp:1461-1467`, `src/parsed_message.h:340`, `src/dht.cpp:1433-1439`)**:
  - Serializes `created` via `to_time_t(created)` / `from_time_t(...)`, anchored against `system_clock::now()` (`include/opendht/utils.h:59-77`) at **1-second resolution**.
  - On a recipient whose `system_clock` is **ahead** of the announcer by $\Delta$, `from_time_t` maps `created` to `recipient_steady_now - \Delta`, reducing the stored value's TTL by $\Delta$ — and if $\Delta > \text{expiration}$, `storageStore` (`src/dht.cpp:1438`: `if (expiration < now) return false;`) **silently drops** the value while `NetworkEngine` still sends a positive `Reply(vid)`!
  - Conversely, on a recipient whose `system_clock` is **behind** the announcer, `created = std::min(creation_date, scheduler.time())` (`src/dht.cpp:2787`) clamps `created` to `now`, extending TTL up to full `expiration`.
- **Proxy Timers & Push Ordering (`src/dht_proxy_server.cpp:395, 956`, `src/dht_proxy_client.cpp:544, 902, 1300`, `src/op_cache.cpp:36, 64`)**:
  - `DhtProxyServer` and `DhtProxyClient` use `asio::system_timer` (wall clock!) for permanent-put and push-subscription expirations (`OP_TIMEOUT = 24h`, `OP_MARGIN = 10min`). Wall-clock jumps forward immediately cancel active permanent puts and push listeners!
  - Push notifications stamp `"t"` in `system_clock` milliseconds (`src/dht_proxy_server.cpp:1066`). `OpValueCache::onValuesExpired` ignores expirations only when `vit->second.updated > t` (`src/op_cache.cpp:41, 64`); same-millisecond or skewed timestamps on ID-only `onValuesExpired(vids, t)` expire newer values without checking `seq`.

### Additional Protocol Failure Modes Verified in Source
1. **Unhandled `Error 401` on `Refresh` & Unhandled `Error 203` (`src/network_engine.cpp:678-695`)**:
   - `Node::received(now, req)` at line 662 **already erased `req->tid` from `node->requests_`** before inspecting the error code!
   - Line 680 only handles `(NOT_FOUND && Refresh)` or `(UNAUTHORIZED && (AnnounceValue || Listen))`.
   - If a storage node rotates both secrets (`rotateSecrets` runs every 15–45 min, `src/dht.cpp:1596-1603`, so after ~30–90 min tokens expire) and replies `Error 401 UNAUTHORIZED` to a `Refresh` (e.g., custom `ValueType` with `expiration > 30min`), `NetworkEngine` logs `"received unknown error message 401"`, leaves `req->state_ == PENDING` in the scheduler, and **retries a request whose `tid` is no longer in `node->requests_`**! Any subsequent replies to those retries are dropped as `"Unable to find transaction with id"`, and after 3 retries `requestStep` calls `node.setExpired()` — tearing down the entire `Node` and all its active listener sockets!
2. **Permanent `(IP, port)` Blacklist on Empty Token (`src/dht.cpp:2704-2707`, `src/network_engine.cpp:475-486`)**:
   - If a `GetValues` or `FindNode` `Reply` has an empty `token`, `onGetValuesDone` calls `network_engine.blacklistNode(node)`. Despite the comment `"LRU cache"` (`src/network_engine.cpp:475`), `blacklist` is an **unbounded `std::set<SockAddr>`** (`include/opendht/network_engine.h:290`) that is **never evicted or cleared** (not even on `connectivityChanged`!).
3. **Anonymous Bootstrap `Ping` Matched by `tid` Alone (`src/network_engine.cpp:651-656` vs `48-51`)**:
   - While `isExpectedReply` checks `request->second->node->getAddr() == from`, `NetworkEngine::process` at lines 651-656 matches `requests.find(msg->tid)` **without checking `from`**, binding the bootstrap request to whichever `(id, from)` answered with that 32-bit `tid`.
4. **Legacy `ValueUpdate` (`ve=0`) Ignores `is_client` (`src/network_engine.cpp:631-637`)**:
   - Calls `onNewNode(node, 2)` unconditionally without `if (not node->isClient())`, inserting client-flagged senders into Kademlia routing buckets.

---

## 7. Security, Quotas, & Trust Boundaries

- **Write Tokens**: `makeToken(addr, old)` (`src/dht.cpp:1605-1636`) hashes `[64-bit secret || IP || port]` to `TOKEN_SIZE = 32` bytes (`include/opendht/dht.h:83`; note `SearchNode::refreshToken` accepts up to `64` bytes, `src/search.h:162`). Validated on `Listen`, `AnnounceValue`, and `Refresh`.
- **Rate Limiting (`include/opendht/rate_limiter.h`, `src/network_engine.cpp:427-447`)**: Sliding 1-second window queue (`std::queue<time_point>`). Defaults: global `MAX_REQUESTS_PER_SEC = 8192/s`, per-IP `1024/s` (`src/dht.cpp:31`, `1727-1731`). Set to `-1` in unit tests to disable.
- **Storage Quotas (`src/storage.h`, `src/dht.cpp:1426-1482, 1534-1582`)**:
  - Max keys: `max_store_keys` (default `MAX_HASHES = 10^9`, configurable).
  - Max values per key: hardcoded `Storage::MAX_VALUES = 65536` (`64 * 1024`, `src/storage.h:97`).
  - Max value size: `MAX_VALUE_SIZE = 65536` bytes (`include/opendht/value.h:59`).
  - Remote byte quota: `max_store_size` (default `64 MiB`), evicting oldest value from the largest-consuming remote `SockAddr` bucket in `expireStore()`.
  - Local byte quota: `max_local_store_size` (default unlimited `-1`), rejecting new local puts when exceeded.
- **Identity Truncation Boundary (`InfoHash` 20B vs `PkId` 32B)**:
  - `PublicKey::getId()` is 20-byte SHA-1 (`InfoHash`); `PublicKey::getLongId()` is 32-byte SHA-256 (`PkId`).
  - `SecureDht` keys `nodesCertificates_` / `nodesPubKeys_` by 32-byte `PkId`, but `Value::recipient` is 20-byte `InfoHash`, `putSigned` checks `v->owner->getId() != getId()` (`src/securedht.cpp:378`), and `CERTIFICATE_TYPE.storePolicy` checks `InfoHash::get(cert.getId()) == id || InfoHash::get(cert.getLongId()) == id` (`include/opendht/default_types.h:76-90`).

---

## 8. Configuration & Tunables for Antithesis Testing

A critical finding for Antithesis harness design is which protocol timers are runtime-configurable vs. hardcoded `constexpr`:

| Parameter | Location | Default | Runtime Configurable? | Antithesis Testing Impact |
| --- | --- | --- | --- | --- |
| `ValueType::expiration` | `include/opendht/value.h:97`, `DhtRunner::registerType` | `10 min` (`USER_DATA`), `7 days` (`CERTIFICATE_TYPE`) | **Yes** (register custom `ValueType` with e.g. `5s–15s` expiration on all nodes!) | Primary lever to exercise TTL expiry, permanent `put` probe/refresh (`expiration - 10s`), `ValueCache` 2x grace, and `Refresh` 404/401 within short Antithesis runs! *(Note: `REANNOUNCE_MARGIN = 10s`, so custom `expiration` should be `>= 15s` to avoid immediate 0s refresh loops.)* |
| `max_store_size`, `max_local_store_size`, `max_store_keys`, `max_searches` | `dht::Config` (`include/opendht/dht.h:61-68`) | `64 MiB`, unlimited, `10^9`, `64K` | **Yes** | Set small (`e.g., max_store_size = 8 KiB, max_store_keys = 32, max_searches = 16`) in dedicated quota/eviction scenarios to trigger eviction deterministically. |
| `max_req_per_sec`, `max_peer_req_per_sec` | `dht::Config` | `8192`, `1024` | **Yes** | Keep default or lower (`e.g., 64`) to test rate-limiter safety and recovery. |
| `maintain_storage`, `public_stable`, `client_mode`, `is_bootstrap`, `persist_path`, `network` | `dht::Config` | `true`, `false`, `false`, `false`, `""`, `0` | **Yes** | Exercise storage migration, state persistence across container kills/restarts, client-only nodes, and network-ID isolation. |
| `LISTEN_EXPIRE_TIME` / `REANNOUNCE_MARGIN` | `include/opendht/dht.h:96-102` | `30s` (`300s` public) / `10s` | `public_stable` toggles `30s` vs `300s` | With `public_stable = false` (default), listener refresh fires every `20s` and `ValueCache` listener expiry fires in `30s` — well within Antithesis run lengths! |
| `OP_MARGIN` (`OpCache` retention) | `src/op_cache.h:20` | `60s` | Hardcoded `constexpr` | `cancelListen` grace expiry requires a `> 60s` window in test runs to exercise `opExpirationJob` cleanup. |
| `Node::MAX_RESPONSE_TIME` / `RX_TIMEOUT` / `RX_MAX_PACKET_TIME` | `node.h:35`, `network_engine.h:129-131` | `3s` / `3s` / `10s` | Hardcoded `constexpr` | Retry backoff (`~3s, ~9s, ~22s`) and fragment reassembly timeouts (`3s–10s`) fit naturally inside 2–5 minute Antithesis test runs. |
| `RX_QUEUE_MAX_DELAY` | `include/opendht/network_utils.h:37` | `650ms` | Hardcoded `constexpr` | Easily triggered by Antithesis CPU throttling / process pause faults! |
| `NODE_EXPIRE_TIME`, `SEARCH_EXPIRE_TIME`, `MAX_STORAGE_MAINTENANCE_EXPIRE_TIME`, `rotateSecrets` | `node.h:32`, `dht.h:93-95`, `dht.cpp:1599` | `10m`, `62m`, `10m`, `15–45m` | Hardcoded `constexpr` | Long timers won't fire in short (<5m) runs unless either run duration is extended, `Dht::shutdown` (which forces `maintainStorage(..., true)`) / `connectivityChanged()` is called, or an optional test-build CMake flag scales protocol constants. |

---

## 9. Build, Containers, Observability, & Hotspots

- **Container Baseline (`docker/`)**:
  - `docker/DockerfileDepsNoble` + `docker/DockerfileNoble` build Ubuntu 24.04 images with `cmake -GNinja`, `OPENDHT_PYTHON=ON`, `OPENDHT_C=ON`, `OPENDHT_PROXY_SERVER=ON`, `OPENDHT_PROXY_CLIENT=ON`, `OPENDHT_PUSH_NOTIFICATIONS=ON`, `OPENDHT_PEER_DISCOVERY=ON`, `OPENDHT_INDEXATION=ON`, `OPENDHT_HTTP=ON`, and `OPENDHT_TOOLS=ON`.
  - `docker/DockerfileDhtnode` provides a multi-stage Alpine image running `/usr/local/bin/dhtnode`.
- **Observability**: Pluggable `dht::Logger` (`include/opendht/logger.h`), `DhtRunner::getNodesStats`, `getNodeInfo`, `getStoreSize`, `getStorageLog`, `getSearchesLog`, `getRoutingTablesLog`, `exportValues`, `exportNodes`, and `DhtProxyServer` `/node/info` + `/node/stats` JSON endpoints.
- **Git Churn Hotspots (Last 120 Commits)**: Highest bug-fix concentration is in `src/op_cache.cpp` / `src/value_cache.h` (multi-source refcounting, sequence numbers, push timestamps), `src/network_engine.cpp` / `src/parsed_message.h` (fragmented `ValueData` reassembly, early-part caps, error-map unpacking), `src/dht_proxy_server.cpp` / `src/dht_proxy_client.cpp` / `src/http.cpp` (Asio thread-safety on socket close/handshake/resolve, push session IDs, destructor races), and `src/dht.cpp` (bootstrap job handle reset, remote vs. local storage quotas, system-clock value exports).
