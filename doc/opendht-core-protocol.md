# OpenDHT Core Protocol Specification

**Source Revision:** `441e26c897f071b102ad4a57a99a4cf033608251` (branch `rfc-spec/gemini`)
**Status:** Project Protocol Specification

**Scope and Notice:** This document specifies the observable core distributed hash table (DHT) protocol implemented in the OpenDHT repository at the revision above. It covers peer discovery, routing, key-value storage, filtered and projected retrieval, value lease refresh, and asynchronous publish-subscribe notifications over unreliable datagrams. Packet byte layout, serialization formats, cryptographic signing and encryption (`SecureDht`), the threaded execution wrapper (`DhtRunner`), and optional proxy, multicast discovery, or push-notification extensions are outside the scope of this specification. Assuming a common wire encoding is supplied separately, an independent implementation following this document will make protocol decisions compatible with OpenDHT; however, **this document alone does not establish or claim wire-level interoperability**.

**Conventions:** The keywords `MUST` and `MUST NOT` are used strictly where a different choice would break a protocol guarantee or prevent peers from working together. Where multiple internal mechanisms produce the same externally observable behavior, only the observable constraint is specified. Compact parenthetical citations of the form `(path:line)` identify non-obvious rules in the source revision; material questions left unsettled by the source evidence are explicitly flagged rather than resolved by invention.

---

## 1. Purpose and Guarantees

### 1.1 Service Provided

A group of nodes running the OpenDHT core protocol forms a decentralized, soft-state directory and notification overlay over UDP/IPv4, UDP/IPv6, or both, scoped to a shared 32-bit network identifier (`network`, default `0`; `src/network_engine.cpp:503`). No node holds a complete directory of peers or stored records, and no central coordinator exists. Instead, every participant chooses a 160-bit node identifier from the same numeric space used to name 160-bit lookup keys, maintains contact information for a small logarithmic subset of peers, and routes toward any key by iteratively querying peers whose identifiers are progressively closer to that key under a shared distance function.

Within a common `network` partition, the overlay provides four primary operations on any non-zero 160-bit key:

1. **Lookup (`find` / `get`):** Locate live routing nodes near a target identifier, retrieve stored values under a key (optionally restricted by equality predicates on metadata fields), or retrieve lightweight projections of selected metadata fields without transferring full payloads.
2. **Announcement (`put`):** Store one or more uniquely identified, typed binary records under a key on the live routing nodes closest to that key, either as a one-shot lease or as a continuously maintained ("permanent") publication.
3. **Lease Extension (`refresh`):** Extend the expiration deadline of a previously announced value on a storage node without re-transmitting its payload.
4. **Subscription (`listen`):** Register continuous interest in a key (optionally filtered by metadata predicates) at the closest routing nodes so those nodes push newly stored, edited, refreshed, or expired values back to the subscriber.

When a node operates on both IPv4 and IPv6, it runs **two independent routing and lookup overlays**—one per address family—sharing a single 160-bit node identifier and a single local key-value store (`include/opendht/dht.h:406-407`, `src/dht.cpp:2031-2038`). An IPv4-only peer and an IPv6-only peer cannot contact each other directly, but a dual-stack peer bridges values across both overlays through its shared local store and can exchange cross-family peer referrals (`src/dht.cpp:2112-2114`, `2609-2612`).

### 1.2 Best-Effort Convergence versus Network-Wide Guarantees

The protocol provides **eventual, probabilistic convergence**, not linearizable consistency, atomic transactions, or guaranteed durability:

- **No atomic visibility:** Storing or editing a value updates individual peers independently across separate datagrams. Concurrent readers querying overlapping sets of peers may observe different subsets of values or versions until announcements, expirations, or refreshes propagate.
- **Soft-state leases:** Every remotely stored value expires automatically after a finite type-specific duration (10 minutes by default; `include/opendht/value.h:77`) unless refreshed or re-announced, and may be evicted earlier if a storage node exhausts per-key or remote-storage memory quotas (`src/dht.cpp:1586-1623`, `src/storage.h:256`).
- **Topology-dependent reachability:** Routing converges on the globally closest live nodes to a key only if the overlay graph is connected and peers return honest, fresh referrals. Network partitions, churn, NAT binding loss, or adversarial referrals can cause two nodes to converge on disjoint neighborhoods.
- **Unauthenticated core identities:** At the core protocol layer, node identifiers, reflexive IP reports, and value metadata are unverified assertions; any peer can claim any non-zero 160-bit node identifier.

### 1.3 Local Observations versus Network-Wide Meaning

Protocol participants act strictly on local observations. Implementing compatible state machines requires distinguishing what an event proves locally from what remains unknown across the network:

| Local Event | What It Establishes Locally | What It Leaves Unknown or Unproven |
| :--- | :--- | :--- |
| **Matched `Reply` to any request** | Bidirectional datagram reachability existed between the local socket and the responder's source `(IP, port)` within the request round-trip; the responder claims a non-zero node ID and reports the requester's reflexive IP (`sa`). | Whether the responder genuinely owns that node ID across time, or whether reachability will persist beyond the current NAT/routing state. |
| **Matched `Reply` to `GetValues` with empty values** | That specific responder held no non-expired values matching the query at the instant it processed the request, and supplied its own view of closer good nodes plus a write token. | Whether matching values exist on closer unqueried nodes, on temporarily unreachable nodes, or in the other IP address family. |
| **Matched `Reply` to `AnnounceValue` (`put`) echoing `vid`** | The responder received a well-formed request carrying a valid token for the sender's `(IP, port)` and processed value `vid`. | **Whether the responder actually stored the value.** By deliberate design, a peer sends the same positive `Reply` even when it silently drops the value due to its distance guard, type storage/edit policy, per-key limit, or storage quota (`src/network_engine.cpp:768-773`, `src/dht.cpp:2774-2833`). |
| **Matched `Reply` to `Refresh` echoing `vid`** | The responder accepted the token and has an active key record for `h` (`src/dht.cpp:2860-2891`). | Even here, if key `h` exists on the responder because of *other* values or listeners while `vid` itself already expired, OpenDHT still returns a positive `Reply` rather than `Error 404` (`src/dht.cpp:2860-2891`, `src/network_engine.cpp:781-787`). |
| **`Error 404` to `Refresh`** | The responder currently holds no storage record at all for key `h` (`src/dht.cpp:2849`, `2892`). | Whether other replicas near `h` still hold `(h, vid)`. |
| **`Error 401` to `AnnounceValue`, `Listen`, or `Refresh`** | The responder rejected the supplied write token (expired secret generation, wrong token, or changed requester `(IP, port)`). | Whether the value or subscription would be accepted once a fresh token is obtained via `FindNode` or `GetValues`. |
| **Matched `Reply` to `Listen`** | The responder validated the token and processed the subscription request (`src/dht.cpp:2718-2737`). | Whether the responder silently ignored registration because its `max_store_keys` table was full (`src/dht.cpp:1496-1497`), or whether future UDP push notifications will survive network loss. |
| **Request timeout (no reply across retries)** | No valid matching reply arrived before the local deadline. | Whether the request was dropped in transit, the reply (or one fragment of a multi-part reply) was dropped, the peer crashed or renumbered, a rate limiter dropped the packet, or a NAT mapping closed. |
| **Search reaches "synced" / operation "done"** | Up to 8 closest non-bad nodes known to this node per active address family have answered with fresh tokens and yielded no closer responsive peers (`src/search.h:974-986`, `1022-1051`). | Whether closer live nodes exist across a routing partition or behind asymmetric reachability failures. |

---

## 2. Protocol Model and Terminology

### 2.1 Identifiers

An **Identifier** is a fixed-length 160-bit (20-byte) quantity, treated as a sequence of 20 unsigned octets indexed $0 \dots 19$ from most significant to least significant (`include/opendht/infohash.h:48-52`).

- **Zero Identifier (`0x00...00`):** All 20 octets equal to `0` (`include/opendht/infohash.h:158-163`). The zero identifier represents "unset / invalid" and **MUST NOT** be used as a node's own identifier or as a target storage/listen/get key (`src/dht.cpp:2002`, `2619`, `2720`, `2764`, `src/network_engine.cpp:571`).

### 2.2 Nodes and Roles

A **Node** is an executing instance of the protocol holding a single non-zero 160-bit **Node Identifier** (`myid`) and bound to one IPv4 datagram endpoint, one IPv6 datagram endpoint, or one of each (`src/dht.cpp:2002`, `2029-2038`). Unless restored from persistent local state or explicitly configured, `myid` is chosen uniformly at random at startup (`src/dht.cpp:2002`, `2931-2932`).

Two independent node flags govern routing participation:

1. **Routing Node vs. Client Node (`is_client`):** Every non-fragment message carries a boolean `is_client` flag (`src/parsed_message.h:79`, `211`).
   - A **routing node** (`is_client = false`) participates fully in the overlay: peers insert it into their routing buckets, return it in closest-node referrals, and store values or subscriptions on it.
   - A **client node** (`is_client = true`) issues queries, announcements, and subscriptions like any peer, but peers **MUST NOT** insert it into routing buckets upon receiving its requests or replies and **MUST NOT** advertise it in closest-node referral lists (`src/network_engine.cpp:662`, `671`, `731`, `src/node_cache.cpp:62`). *(Implementation anomaly flagged in Section 3.2.10: legacy `ValueUpdate` handling omits this check.)*
2. **Bootstrap Split Policy (`is_bootstrap`):** A local-only configuration flag allowing a node to split routing buckets outside its own identifier prefix up to depth 6 so it retains a broader cross-section of the overlay (`src/dht.cpp:2033`, `2037`, `src/routing_table.cpp:236`; note that internally the routing-table field storing `config.is_bootstrap` is confusingly named `is_client`).

### 2.3 Keys

A **Key** (`h`) is any non-zero 160-bit identifier naming an entry in the distributed directory. Keys occupy the exact same 160-bit space as node identifiers. Multiple independent values and multiple subscriber registrations can coexist simultaneously under a single key.

### 2.4 Values, Value Types, and Queries

#### 2.4.1 Value

A **Value** is a structured record stored under a key (`include/opendht/value.h:145-162`, `537-568`). At the core protocol level, a value consists of:

- **`id` (64-bit unsigned value identifier):** Uniquely identifies this value among all values stored under the same key. `0` is reserved as invalid; every announced value **MUST** carry `id != 0` (`include/opendht/value.h:158`, `src/dht.cpp:2789`). When a local caller submits a value with `id == 0`, the originating node assigns a random non-zero 64-bit `id` (avoiding collisions with locally stored values at that key) before announcing it (`src/dht.cpp:1071-1079`).
- **`type` (16-bit unsigned type identifier):** Selects storage lifetime and validation/edition policies (default `0`, generic user data; `include/opendht/value.h:81`, `547`).
- **Payload (`data` or opaque `cypher`):** Arbitrary binary octets. Under the default storage policy, the sum of a value's payload and variable-length metadata fields is bounded by `65536` octets (64 KiB; `include/opendht/value.h:76`, `src/value.cpp:75-83`). When an encrypted payload (`cypher`) is present, the core protocol stores and forwards it as uninterpreted opaque octets (`include/opendht/value.h:350`).
- **`seq`:** A 16-bit unsigned sequence number (default `0`) ordering successive editions of a mutable value (`include/opendht/value.h:550`).
- **Optional Metadata:**
  - `owner`: Optional owner public-key descriptor yielding a 160-bit owner identifier, accompanied by an optional opaque `signature` (`include/opendht/value.h:541`, `551`). The core protocol neither generates nor verifies cryptographic signatures unless a registered value-type policy does so.
  - `recipient`: Optional 160-bit identifier (`0` if unset; `include/opendht/value.h:544`).
  - `user_type`: Optional application-level string label (`include/opendht/value.h:549`).
  - `priority`: Unsigned integer priority tag (default `0`; `include/opendht/value.h:553`).
  - `push_type`: Optional push-notification tag string (`include/opendht/value.h:554`).

**Value Equality:** Two values are considered equal (`include/opendht/value.h:471-478`) if and only if their `id` fields match and:
- when encrypted (`cypher` non-empty): their `cypher` blobs are identical;
- when unencrypted (`cypher` empty): their `owner`, `type`, `data`, `user_type`, and `signature` fields are identical.
Crucially, **value equality ignores `seq`, `recipient`, `priority`, and `push_type`**. Re-announcing a value that compares equal to an already stored `(key, id)` is treated as a lease refresh rather than an edit (`src/dht.cpp:2797-2804`, `src/storage.h:229-236`, `src/value_cache.h:168-174`).

#### 2.4.2 Value Types

Each node maintains a local type registry mapping 16-bit `type` identifiers to three local rules (`include/opendht/value.h:80-134`):

1. **`expiration`:** Nominal lease duration from creation or last refresh. Unregistered type IDs fall back to generic user data (`type = 0`), whose `expiration` is **10 minutes** (`include/opendht/value.h:77`, `126-130`).
2. **`store_policy(key, value, sender_id, sender_addr)`:** Admission predicate evaluated on initial remote announcement (may also rewrite `value`). Default: accepts iff total value size $\le 65536$ octets (`src/value.cpp:75-83`).
3. **`edit_policy(key, old_value, new_value, sender_id, sender_addr)`:** Replacement predicate evaluated when a remote `put` presents `(key, id)` already in local storage with unequal content. Default: **`false`** (`include/opendht/value.h:88-92`)—by default, stored values are immutable until they expire.

> **Flagged Boundary — Registered Built-In Types:** A bare core node starts with an empty type registry, so all types default to `type = 0` rules (10-minute expiration, 64 KiB cap, edits forbidden) unless types are explicitly registered (`include/opendht/value.h:123-133`, `src/dht.cpp:1993-2055`). The repository also defines optional standard type descriptors (`src/default_types.cpp:74-89`: type `1` [5 min], type `2` service announcement [15 min, rewriting the stored endpoint IP to the announcer's observed source IP while keeping its non-zero advertised port, `src/default_types.cpp:54-67`], type `3` [5 min], type `4` [7 days], type `5` [1 min]). Peers sharing non-default type IDs need matching `expiration` and `edit_policy` definitions so refresh cadences and subscriber cache lifetimes align.

#### 2.4.3 Queries (`Where` Filters and `Select` Projections)

Reads and subscriptions carry an optional **Query** (`include/opendht/value.h:768-803`) composed of two parts over five queryable fields—`Id` (`id`), `ValueType` (`type`), `OwnerPk` (`owner` ID), `SeqNum` (`seq`), and `UserType` (`user_type`) (`include/opendht/value.h:148-156`):

- **`Where` (Filter):** A conjunction (logical AND) of zero or more exact-match field predicates (`Field == constant`). An empty `Where` matches all values at the key (`include/opendht/value.h:692-766`).
- **`Select` (Projection):** A set of zero or more field identifiers from the same five fields (`include/opendht/value.h:617-690`).
  - When `Select` is **empty**, the responder returns complete `Value` records matching `Where`.
  - When `Select` is **non-empty**, the responder returns lightweight **Field Value Index** tuples (`FieldValueIndex`), each containing only the requested fields extracted from one matching `Value` (`include/opendht/value.h:575-614`, `src/network_engine.cpp:1187-1210`).

**Query Subsumption Asymmetry (`src/search.h:29-35`, `include/opendht/value.h:684-689`, `758-765`, `791-802`):**
- An unprojected query $Q_1$ (`Select` empty) is satisfied by an already-issued unprojected query $Q_2$ iff $Q_1.\text{Where}$ is at least as restrictive as $Q_2.\text{Where}$ (every predicate in $Q_2.\text{Where}$ also appears with the same value in $Q_1.\text{Where}$), because the requester receives full `Value` objects and filters any extra constraints locally.
- A projected query $Q_1$ (`Select` non-empty) is satisfied by $Q_2$ only if $Q_1.\text{Select} \subseteq Q_2.\text{Select}$ **and** their `Where` predicate sets are **identical** ($Q_1.\text{Where} \subseteq Q_2.\text{Where}$ and $Q_2.\text{Where} \subseteq Q_1.\text{Where}$), because projected tuples omit unselected fields and therefore cannot be re-filtered locally on unprojected `Where` predicates (`tests/test_value.cpp:88-112`, `tests/test_networkengine.cpp:515-652`).

### 2.5 Contacts and Endpoint Validity

A **Contact** is a pair `(id, addr)` associating a non-zero 160-bit Node ID with a unicast UDP socket address `(IP, port)` of family `AF_INET` (IPv4) or `AF_INET6` (IPv6).

- **Martian / Invalid Endpoints:** Any socket address meeting any of the following conditions is invalid ("martian") and **MUST** be ignored both as a packet source and inside contact referral lists (`src/network_engine.cpp:429-452`, `471`, `1084`, `1100`):
  - UDP port is `0`;
  - IPv4 address starts with octet `0` (`0.0.0.0/8`) or an octet $\ge 224$ (`224.0.0.0/3`, covering multicast, reserved, and broadcast);
  - IPv6 address is `::` (unspecified), starts with `0xff` (`ff00::/8` multicast), or has prefix `::ffff:0:0/96` (IPv4-mapped IPv6).
- **IPv4-Mapped IPv6 Normalization:** If the local Dual/IPv6 socket delivers an incoming packet from an IPv4-mapped IPv6 address (`::ffff:a.b.c.d`), the node normalizes the source address to native IPv4 (`AF_INET`) before any validation, peer lookup, or routing (`src/network_engine.cpp:470`, `src/sockaddr.cpp:259-269`).
- **Loopback Referral Substitution:** When deserializing a referred contact `(id, ref_addr)` from a message received from `sender_addr`, if `ref_addr` is a loopback address (`127.0.0.0/8` for IPv4 or `::1` for IPv6) of the **same address family** as `sender_addr`, the receiver replaces `ref_addr`'s IP with `sender_addr`'s IP while keeping `ref_addr`'s port (`src/network_engine.cpp:1080-1083`, `1096-1099`). This allows co-located nodes on a host or private link to refer peers to siblings without knowing their own external IP.

### 2.6 The XOR Distance Rule

Given two 160-bit identifiers $A$ and $B$, their **distance** $d(A, B)$ is the 160-bit unsigned integer formed by bitwise exclusive-OR (`XOR`, $\oplus$), interpreted in **big-endian** byte and bit order (octet `0` most significant; bit `7` of octet `0`, mask `0x80`, most significant; `include/opendht/infohash.h:169-199`, `tests/test_infohash.cpp:104-119`):

$$d(A, B) = A \oplus B \in [0, 2^{160} - 1]$$

Identifier $A$ is **closer** to target $K$ than identifier $B$ iff $d(A, K) < d(B, K)$, i.e., at the first octet index $i \in [0, 19]$ where $(A_i \oplus K_i) \ne (B_i \oplus K_i)$, the unsigned byte $(A_i \oplus K_i) < (B_i \oplus K_i)$ (`include/opendht/infohash.h:189-199`). Every node **MUST** use this exact ordering for closest-node selection, search frontier sorting, and storage distance guards.

Three properties of XOR make decentralized routing work without global coordination:

1. **Identity & Symmetry:** $d(A, B) = 0 \iff A = B$, and $d(A, B) = d(B, A)$ for all $A, B$.
2. **Strict Uniqueness per Target:** For any fixed target $K$ and any two distinct identifiers $A \ne B$, $d(A, K) \ne d(B, K)$. Ties between distinct node IDs never occur.
3. **Prefix Alignment (`commonBits`):** The number of leading zero bits of $A \oplus B$ equals the length $p \in [0, 160]$ of the longest common binary prefix shared by $A$ and $B$ (`include/opendht/infohash.h:169-186`). Any identifier sharing a $(p+1)$-bit prefix with $K$ is strictly closer to $K$ than every identifier sharing only a $p$-bit prefix with $K$.

### 2.7 Prefix Routing and Iterative Convergence

Because XOR distance aligns strictly with shared binary prefixes, a node does not need to know all peers in the overlay. For each active address family, a node partitions the entire identifier range $[0, 2^{160})$ into a contiguous, non-overlapping list of half-open intervals $[b_{\text{first}}, b_{\text{next\_first}})$ called **buckets** (`include/opendht/routing_table.h:16-66`). Each bucket stores at most $k = 8$ (`TARGET_NODES`) routing peers plus one replacement candidate (`cached`).

Initially a routing table has a single root bucket covering $[0, 2^{160})$. Whenever the bucket whose range contains the node's own identifier `myid` overflows, the node splits that bucket at its numeric midpoint into two child buckets fixing one additional prefix bit (`src/routing_table.cpp:144-189`, `236-240`). Consequently:

- A node maintains **coarse** buckets for subtrees differing from `myid` in early high-order bits ($k = 8$ contacts for the entire opposite half of the identifier space, $k = 8$ for the opposite quarter, and so on) and **fine** buckets near `myid`.
- When looking up an arbitrary key $K$ that shares $p$ leading bits with `myid`, the node consults its own contacts matching $K$ in the first $p+1$ bits (if known). Because those contacts live inside that $(p+1)$-bit subtree, *their* routing tables are finely split around that subtree and hold contacts matching $K$ in $p+2$ or more bits. Each round of queries typically resolves at least one additional prefix bit, reaching the $k$ closest nodes in $O(\log N)$ network round-trips for an $N$-node overlay while maintaining only $O(k \log N)$ contacts locally.

### 2.8 Worked Example: Iterative Lookup in a 4-Bit Space

To illustrate routing with tiny numbers, consider a simplified 4-bit identifier space (`0000` through `1111`, distances $0 \dots 15$) with bucket/search target width $k = 2$:

- Suppose Node $N_0$ has identifier `0010` and wants to look up key $K = \text{1101}$.
- $N_0$'s own distance to $K$ is $d(\text{0010}, \text{1101}) = \text{1111}_2 = 15$.
- $N_0$'s routing table is finely split near `0xxx`, knowing $N_1 = \text{0101}$, and holds just one contact in the distant `1xxx` half-space: $N_2 = \text{1001}$.
  - $d(N_1, K) = \text{0101} \oplus \text{1101} = \text{1000}_2 = 8$.
  - $d(N_2, K) = \text{1001} \oplus \text{1101} = \text{0100}_2 = 4$.
- **Step 1 (Seed frontier):** $N_0$ initializes its search list for $K = \text{1101}$ sorted by ascending XOR distance: $[N_2 (d=4),\; N_1 (d=8)]$.
- **Step 2 (First query):** $N_0$ sends `GetValues(h = 1101)` to its closest unqueried peer, $N_2$ (`1001`). Because $N_2$'s own ID starts with `1`, $N_2$'s routing table is split across `10xx` and `11xx`. $N_2$ holds no values for `1101`, so it replies with an opaque write token $T_2$ and its $k=2$ closest known live contacts to `1101`: $N_3 = \text{1100}$ and $N_4 = \text{1111}$.
- **Step 3 (Refine frontier):** $N_0$ computes their distances to $K = \text{1101}$:
  - $d(N_3, K) = \text{1100} \oplus \text{1101} = \text{0001}_2 = 1$.
  - $d(N_4, K) = \text{1111} \oplus \text{1101} = \text{0010}_2 = 2$.
  $N_0$ inserts both into its sorted search list, which becomes $[N_3 (d=1),\; N_4 (d=2),\; N_2 (d=4),\; N_1 (d=8)]$, where only $N_2$ is synced so far.
- **Step 4 (Converge):** $N_0$ queries $N_3$ (`1100`) and $N_4$ (`1111`). $N_3$ replies with token $T_3$, stored value $V$, and referral $[N_4]$; $N_4$ replies with token $T_4$, stored value $V$, and referral $[N_3]$. Neither reply introduces an unqueried peer closer than $N_4$ ($d=2$).
- **Step 5 (Synced):** The top $k = 2$ live peers in $N_0$'s search list—$N_3$ and $N_4$—have both replied and supplied valid tokens $T_3, T_4$. $N_0$ delivers $V$ to its caller and can immediately use $T_3$ and $T_4$ to announce a value or subscribe (`listen`) at $K = \text{1101}$.

### 2.9 Network and Clock Assumptions

#### 2.9.1 Network Assumptions

- **Unreliable Datagram Transport:** Packets may be lost, reordered, duplicated, or corrupted/truncated; the protocol uses explicit transaction IDs, per-request retransmission with exponential backoff, and byte-offset tracking for multi-part payloads.
- **Endpoint Stability Across Short Horizons:** Write tokens are bound by their issuer to the requester's observed UDP source `(IP, port)` (`src/dht.cpp:1659-1700`), and multi-part value reassembly keys fragments by `(source IP, source port, tid)` (`include/opendht/network_engine.h:408`). A node's external `(IP, port)` as seen by a given peer must remain stable between obtaining a token (`FindNode`/`GetValues`) and spending it (`AnnounceValue`/`Refresh`/`Listen`, up to 10 minutes cached locally), and across any multi-part transfer (up to 10 seconds).
- **NAT Traversal Constraints:** The protocol includes no ICE/STUN hole-punching handshake. A node behind an endpoint-independent ("cone") NAT can initiate outbound requests and receive replies and `Listen` pushes as long as periodic refreshes keep its NAT mapping open (`30 s` default vs. `5 min` when `public_stable = true`; `include/opendht/dht.h:363-364`). Under an address- or port-dependent ("symmetric") NAT that assigns a distinct external port per destination, per-peer tokens still work with each individual peer, and reflexive public-address voting (`sa`) still agrees on the external IP (since `sa` carries no port), while incoming unsolicited requests from unseen peers cannot traverse the NAT.

#### 2.9.2 Clock Assumptions

- **Local Monotonic Clock Required:** Every node requires a local monotonic clock (`include/opendht/utils.h:61`) advancing at approximately real time (millisecond precision for 500 ms–10 s request/reassembly timers; minute precision for 10 min–120 min routing, token, and lease lifetimes).
- **No Global Wall-Clock Synchronization Required for Safety:** Peers never compare timestamps to order concurrent writes (mutable value ordering uses `seq`) or to authenticate messages. The **only** shared wall-clock timestamp transmitted between peers is an optional creation instant `created` in one-shot `AnnounceValue` and `UpdateValue` messages (`src/network_engine.cpp:1422`, `1515`), included only when strictly earlier than the sender's current time. Upon receipt, a peer clamps `created = min(received_created, local_now)` and bounds expiration at `created + type.expiration` (`src/dht.cpp:1433-1439`, `2787`). Thus:
  - A peer whose wall clock runs **ahead** of a recipient cannot obtain an extended storage lease (clamped to `local_now + type.expiration`).
  - However, if a sender's wall clock lags behind a recipient's wall clock by $\Delta t$ and the sender includes `created` (which happens on one-shot re-announcements/replications where `created < sender_now`), the recipient shortens the stored lease by $\Delta t$, dropping the value immediately if $\Delta t > \text{type.expiration}$ (`src/dht.cpp:1439`). Permanent announcements avoid this entirely by omitting `created` so recipients measure expiration from their own `local_now` (`src/dht.cpp:587`, `src/network_engine.cpp:1422`).

---

## 3. Logical Messages

### 3.1 Common Envelope, Ingress Filtering, and Opaque Tokens

#### 3.1.1 Common Logical Fields

Every logical message belongs to one of five wire categories (`src/parsed_message.h:218-241`): **Request** (`Ping`, `FindNode`, `GetValues`, `AnnounceValue`, `Refresh`, `Listen`, `UpdateValue`), **Reply**, **Error**, **ValueUpdate** (legacy one-way notification), or **ValueData** (one-way value fragment). Except where noted for `ValueData`, every message carries:

- **`network` (`NetId`, 32-bit unsigned integer, default `0`):** Overlay identifier. A receiver **MUST** silently discard any packet whose `network` does not equal its own configured `network` (`src/network_engine.cpp:503-506`).
- **`tid` (`Tid`, 32-bit unsigned integer):** Transaction identifier correlating requests, replies, errors, fragments, and legacy listener sockets (`src/parsed_message.h:85`, `205`). OpenDHT allocates `tid` per peer from a wrapping 32-bit counter that skips `0` (`include/opendht/node.h:116-121`); senders **MUST** use a non-zero `tid` on requests.
- **`id` (160-bit Node ID):** Sender's node identifier. Required on all requests, `Reply`, and `ValueUpdate`; included by OpenDHT on `Error` (`src/network_engine.cpp:808`); omitted on `ValueData` fragments (`src/network_engine.cpp:1148-1155`). For every message type other than `ValueData`, if `id` is zero (`0x00...00`) or equals the receiver's own `myid`, the receiver **MUST** silently discard the message (`src/network_engine.cpp:571-575`).
- **`is_client` (boolean, default `false`):** Indicates whether the sender operates in client-only mode (`src/parsed_message.h:79`, `211`). Omitted or `false` for routing nodes; omitted on `ValueData`.
- **`ua` (string, optional):** Informational implementation tag (`"o2"` in this revision; `src/network_engine.cpp:28`). Ignored by protocol logic.

#### 3.1.2 Ingress Pre-Processing Pipeline

Upon receiving a UDP datagram from `raw_from`, a node executes the following checks in order before message-specific state transitions (`src/network_engine.cpp:468-623`):

1. **Mapped-Address Normalization:** Convert `::ffff:a.b.c.d` source addresses to `AF_INET` `a.b.c.d` keeping the UDP port (`src/network_engine.cpp:470`). Let the resulting endpoint be `from`.
2. **Endpoint Screening:** If `from` is martian (Section 2.5) or appears in the local `blacklist`, drop silently (`src/network_engine.cpp:471-479`).
3. **Decode & Network Check:** Decode the logical message; if malformed or `msg.network != local_network`, drop silently (`src/network_engine.cpp:482-506`).
4. **Fragment Interception (`ValueData`):** If `msg` is `ValueData`, route directly to the multi-part reassembly buffer keyed by `(from, msg.tid)` (Section 3.2.11); only if reassembly completes the parent message does execution continue at Step 8 (`src/network_engine.cpp:509-569`).
5. **Sender ID Check:** If `msg.id == 0` or `msg.id == myid`, drop silently (`src/network_engine.cpp:571-575`).
6. **Inbound Rate Limiting:** If `msg` is **neither** `Reply` **nor** `Error`, check per-endpoint (`from`) and global sliding 1-second request quotas (defaults: `1024` req/s per endpoint, `8192` req/s global; `src/dht.cpp:29`, `1985-1990`, `src/network_engine.cpp:407-426`, `578-583`). If exceeded, drop silently. `Reply` and `Error` bypass rate limiting (`src/network_engine.cpp:578`).
7. **Expected-Reply Gate & Multi-Part Header Buffering:**
   - If `msg` is `Reply` and carries multi-part value declarations (`value_parts` non-empty), verify `isExpectedReply(msg, from)` (Section 3.3); if unexpected, drop silently **without** updating peer cache or routing state (`src/network_engine.cpp:586-589`).
   - If `msg` (any type) declares `value_parts`, create or merge its multi-part entry under `(from, msg.tid)` (subject to rate limiting when creating a new entry) and wait until all byte ranges arrive (`src/network_engine.cpp:591-621`).
8. **Protocol Dispatch:** Pass the complete logical message `(msg, from)` to message dispatch (Section 3.3).

#### 3.1.3 Opaque Write/Subscribe Tokens

Tokens prevent off-path source-address spoofing on state-allocating requests (`AnnounceValue`, `Refresh`, `Listen`). Their exact byte construction is entirely local to the issuing node and omitted here; observable token rules are:

- **Who supplies a token:** A node **MUST** supply a fresh non-empty opaque `token` bound to the recipient's UDP `(IP, port)` in every `Reply` to `FindNode`, `GetValues`, and `Listen`, and in every outbound listener push (`UpdateValue`, and legacy `ve = 0` `Reply` / `ValueUpdate`) (`src/dht.cpp:2608`, `2627`, `2735`, `1396`, `1506`, `1564`, `2876`).
- **Size constraint:** To interoperate with OpenDHT, an issued token **MUST** contain between `1` and `64` octets inclusive. OpenDHT rejects empty tokens and silently refuses to store any token exceeding 64 octets (`src/search.h:153`, `169`, `925`; OpenDHT itself emits 32-octet tokens, `include/opendht/dht.h:370`).
- **Mandatory presence on `FindNode` / `GetValues` replies:** Every `Reply` to `FindNode` or `GetValues` **MUST** carry a non-empty `token`. In OpenDHT, `FindNode` replies during a search are processed by the same handler as `GetValues` replies (`src/dht.cpp:451`, `2640`); if the reply's `token` is empty, the requester discards the payload, marks the responder expired, and **permanently adds the responder's `(IP, port)` to its local blacklist** (`src/dht.cpp:2704-2707`, `src/network_engine.cpp:455-459`).
- **Who must return a token:** A requester **MUST** include the most recent token received from peer $P$ in every `AnnounceValue`, `Refresh`, and `Listen` request sent to $P$ (`src/dht.cpp:414`, `426`, `612`, `696`).
- **Validation and lifetime:** When $P$ receives `AnnounceValue`, `Refresh`, or `Listen` from `from`, $P$ checks whether `token` matches `from` (`(IP, port)`) under either $P$'s current token generation or its immediately preceding generation (`src/dht.cpp:1690-1700`, `2725`, `2770`, `2840`). OpenDHT rotates generations every uniform random 15–45 minutes (`src/dht.cpp:1649-1656`), giving an unchanged client endpoint a valid token lifetime of at least 15 minutes (and up to 90 minutes). If `token` is empty or fails validation, $P$ **MUST** reject the request with `Error 401` (`UNAUTHORIZED`).

---

### 3.2 Message Catalog

#### 3.2.1 `Ping` (Request)

- **Sender $\to$ Recipient:** Any node $\to$ any target endpoint (peer Node ID may be known or initially unknown during bootstrap; `include/opendht/network_engine.h:295`).
- **Purpose:** Verify bidirectional reachability, learn a bootstrap peer's Node ID, check dubious or replacement routing contacts, and obtain the sender's reflexive IP address.
- **Parameters:** Common request envelope (`network`, `tid`, `id`, `is_client`, `ua`). No method-specific parameters (`src/network_engine.cpp:855-862`).
- **Recipient Processing (`src/network_engine.cpp:730-741`):**
  1. Record sender contact `(msg.id, from)` in peer cache with `confirm = true`; if `!msg.is_client`, offer sender to routing table with `confirm = 1`.
  2. Respond immediately with a `Reply` (`Pong`) echoing `msg.tid`, recipient's `myid`, and reflexive source IP `sa = from.ip`.

#### 3.2.2 `FindNode` (`find`, Request)

- **Sender $\to$ Recipient:** Any node $\to$ known routing peer.
- **Purpose:** Discover live routing contacts closer to `target` in one or both IP address families and obtain a write `token`.
- **Parameters (`src/network_engine.cpp:934-949`, `src/parsed_message.h:256-272`):**
  - `target` (required, 160-bit Identifier): Target identifier around which closest nodes are sought (may be any 160-bit value; `onFindNode` does not reject zero, though searches always use non-zero targets).
  - `want` (conditional, bitmask: `1` = `WANT4` IPv4, `2` = `WANT6` IPv6): Requested contact families. Dual-stack OpenDHT sends `WANT4 | WANT6` (`3`) during maintenance when cross-family discovery is desired (`src/dht.cpp:2087`, `2113`) and omits `want` on single-family search steps (`src/dht.cpp:449`). When `want` is omitted or has neither bit set, the recipient defaults to returning contacts matching `from`'s address family only (`src/network_engine.cpp:1289-1295`).
- **Recipient Processing (`src/dht.cpp:2604-2615`, `src/network_engine.cpp:742-749`):**
  1. Update peer cache and (if `!msg.is_client`) routing table (`confirm = 1`).
  2. Issue a fresh `token` for `from`.
  3. Select up to `TARGET_NODES = 8` closest **good** (`isGood(now)`) non-client nodes to `target` from the IPv4 routing table (if IPv4 requested) and/or IPv6 routing table (if IPv6 requested), **excluding the requesting peer `msg.id` itself** (`src/network_engine.cpp:1265`).
  4. Send `Reply` echoing `msg.tid` with `myid`, `sa`, `token`, and the selected `nodes4` and/or `nodes6` contact lists.

#### 3.2.3 `GetValues` (`get`, Request)

- **Sender $\to$ Recipient:** Any node $\to$ known peer.
- **Purpose:** Retrieve stored values (or projected metadata fields) under key `h` matching an optional `Query`, while simultaneously obtaining closer node referrals and a write `token`.
- **Parameters (`src/network_engine.cpp:994-1017`):**
  - `h` (required, non-zero 160-bit Key): Lookup key.
  - `query` (optional, `Query` = `Select` + `Where`): Server-side filter and optional field projection; defaults to `SELECT * WHERE true` if omitted.
  - `want` (optional, `WANT4` / `WANT6` bitmask): Requested referral families; defaults to `from`'s family if omitted (`src/network_engine.cpp:1289-1295`).
- **Recipient Processing (`src/dht.cpp:2617-2637`, `src/network_engine.cpp:750-758`, `1179-1250`):**
  1. Update peer cache and (if `!msg.is_client`) routing table (`confirm = 1`).
  2. If `h == 0`, abort and send `Error 203` (`NON_AUTHORITATIVE_INFORMATION`; `src/dht.cpp:2619-2623`).
  3. Issue a fresh `token` for `from` and select up to 8 closest good nodes to `h` for each requested family (excluding `msg.id`; `src/dht.cpp:2628-2629`, `src/network_engine.cpp:756`, `1286-1299`).
  4. Collect all locally stored, non-expired values under `h` satisfying `query.where`.
  5. Send `Reply` echoing `msg.tid` with `myid`, `sa`, `token`, `nodes4`/`nodes6`, and:
     - if `query.select` is **non-empty**: `fields` containing one projected field tuple per matching value (subject to the wire transport's maximum field-list payload capacity, beyond which trailing tuples are omitted; `src/network_engine.cpp:1199-1202`);
     - if `query.select` is **empty**: `values` containing the matching `Value` records (either inline or via multi-part value transfer, Section 3.2.11; `src/network_engine.cpp:1211-1249`).

#### 3.2.4 `AnnounceValue` (`put`, Request)

- **Sender $\to$ Recipient:** Any node $\to$ synced peer from which a valid `token` is held.
- **Purpose:** Store, refresh (if equal), or edit (if permitted by the value type's `edit_policy`) one or more values under key `h`.
- **Parameters (`src/network_engine.cpp:1404-1449`, `src/parsed_message.h:274-305`):**
  - `h` (required, non-zero 160-bit Key): Storage key.
  - `token` (required, opaque token): Write token previously issued by recipient to `from`.
  - `values` (required, list of `Value`s, inline or via multi-part transfer): Values to store; each value **MUST** have `id != 0` (`src/dht.cpp:2789`). (OpenDHT announces one value per `AnnounceValue` request, `src/network_engine.cpp:1426`, though a recipient processes all elements in a multi-value list.)
  - `created` (conditional, wall-clock creation instant): Original creation time. Included **only** when strictly earlier than the sender's `local_now` (e.g., one-shot re-announcements or storage handoff); omitted when not earlier than `local_now` (all permanent announcements and fresh puts), in which case the recipient uses its own `now` (`src/network_engine.cpp:1422-1425`, `src/dht.cpp:2787`).
- **Recipient Processing (`src/dht.cpp:2757-2834`, `src/network_engine.cpp:759-773`):**
  1. Update peer record and (if `!msg.is_client`) routing table (`confirm = 1`).
  2. If `h == 0`, send `Error 203` (`src/dht.cpp:2764-2768`).
  3. If `token` is invalid for `from`, send `Error 401` (`src/dht.cpp:2770-2774`).
  4. **Target Distance Guard (`src/dht.cpp:2776-2785`):** Select up to `14` (`SEARCH_NODES`) closest good nodes to `h` from the routing table of `from`'s address family. If at least `8` (`TARGET_NODES`) good nodes are found **and** the farthest of those returned nodes is strictly closer to `h` than `myid`, drop all values in the request without storing them, **but proceed to Step 7 to send positive `Reply` messages**.
  5. Compute `effective_created = min(msg.created, now)` (or `now` if `created` was omitted).
  6. Iterate through `msg.values` in order:
     - If `v.id == 0`, immediately abort processing remaining values and send `Error 203` (`src/dht.cpp:2789-2793`). *(Any earlier values in the list already stored before the invalid element remain stored.)*
     - Look up existing stored value `lv` with `v.id` at key `h`:
       - **Existing & equal (`lv == v`):** Refresh `lv`'s lease (`lv.created = now`, `lv.expiration = max(lv.expiration, now + type.expiration)`) and notify remote subscribers of the refresh (`src/dht.cpp:2797-2804`).
       - **Existing & unequal (`lv != v`):** Evaluate `edit_policy(h, lv, v, msg.id, from)` of `lv`'s value type. If `true`, replace `lv` with `v` using `effective_created` and notify local and matching remote subscribers; if `false`, silently ignore `v` (`src/dht.cpp:2805-2817`).
       - **Not yet stored:** Evaluate `store_policy(h, v, msg.id, from)` of `v`'s value type. If `true`, insert into local store (provided `effective_created + type.expiration >= now` and key/value caps permit, evicting oldest values from the largest remote-IP quota consumer if total remote storage exceeds `max_store_size`; `src/dht.cpp:1439-1488`, `1586-1623`, `src/storage.h:256`) and notify local and matching remote subscribers (`src/dht.cpp:1370-1422`, `2819-2831`).
  7. **Deliberate Unconditional Acknowledgement (`src/network_engine.cpp:768-773`):** Unless Step 2, 3, or 6a sent an `Error`, send one `Reply` echoing `msg.tid` and `vid = v.id` for every value `v` in `msg.values`, **even if Step 4 or Step 6 rejected or evicted `v`**.

#### 3.2.5 `Refresh` (`refresh`, Request)

- **Sender $\to$ Recipient:** Node maintaining a permanent `put` $\to$ synced storage peer believed to hold `(h, vid)`.
- **Purpose:** Extend the expiration lease of `(h, vid)` without re-sending the value payload.
- **Parameters (`src/network_engine.cpp:1564-1595`):**
  - `h` (required, 160-bit Key): Key under which the value was stored.
  - `vid` (required, 64-bit value ID): Identifier of the value to refresh.
  - `token` (required, opaque token): Write token previously issued by recipient to `from`.
- **Recipient Processing (`src/dht.cpp:2836-2893`, `src/network_engine.cpp:774-782`):**
  1. Update peer record and (if `!msg.is_client`) routing table (`confirm = 1`).
  2. If `token` is invalid for `from`, send `Error 401` (`src/dht.cpp:2840-2843`).
  3. Look up key `h` in local storage:
     - If key `h` has **no active key record at all** (neither stored values nor active listeners), send `Error 404` (`NOT_FOUND`; `src/dht.cpp:2849-2851`, `2892`).
     - If key `h` has an active key record: notify all remote subscribers on `h` that `vid` was refreshed; if `vid` is present under `h`, set `created = now`, set `expiration = max(expiration, now + type.expiration)`, and reschedule its expiration timer (`src/dht.cpp:2860-2891`, `src/storage.h:169-184`); finally send `Reply` echoing `msg.tid` and `vid` (`src/network_engine.cpp:781`).

> **Flagged Quirk — `Refresh` When Key `h` Exists Without `vid`:** In OpenDHT (`src/dht.cpp:2860-2891`), refreshing `(h, vid)` succeeds whenever a key record for `h` exists, even if `vid` itself already expired while another value or listener kept `h` allocated. Consequently, the storage node sends a positive `Reply(vid)` (and a spurious subscriber refresh for `vid`) instead of `Error 404`, so the permanent announcer does not re-upload `vid` until `h` is completely deallocated or the peer's 10-minute sync window expires and triggers a fresh probe. Returning `Error 404` whenever `(h, vid)` itself is absent is strictly more accurate and cleanly triggers the requester's `404 -> AnnounceValue` fallback (`src/dht.cpp:544-552`).

#### 3.2.6 `Listen` (`listen`, Request)

- **Sender $\to$ Recipient:** Subscriber node $\to$ synced peer among the `LISTEN_NODES = 4` closest non-bad nodes to `h`.
- **Purpose:** Open or refresh a push-notification subscription on key `h` filtered by `query`.
- **Parameters (`src/network_engine.cpp:1304-1342`):**
  - `h` (required, non-zero 160-bit Key): Subscribed key.
  - `token` (required, opaque bytes): Write token previously issued by recipient to `from`.
  - `sid` (`socket_id`, required, non-zero 32-bit `Tid`): Subscriber-allocated channel identifier scoped to `(recipient_node, sid)` (`include/opendht/node.h:119`, `src/node.cpp:114-121`).
  - `query` (optional, `Query`): Filter/projection for pushed values.
  - `version` (`ve`, optional integer, default `0` if omitted): Notification protocol version. OpenDHT always sends `ve = 1` (`src/network_engine.cpp:1330`).
  - `want` (optional bitmask): Sent by OpenDHT when dual-stack (`src/network_engine.cpp:1322`), though unused in the `Listen` confirmation reply (`src/network_engine.cpp:788-789`).
- **Recipient Processing (`src/dht.cpp:1492-1520`, `2718-2737`, `src/network_engine.cpp:783-791`):**
  1. Update peer cache and (if `!msg.is_client`) routing table (`confirm = 1`).
  2. If `h == 0`, send `Error 203` (`src/dht.cpp:2720-2724`).
  3. If `!tokenMatch(token, from)`, send `Error 401` (`src/dht.cpp:2725-2729`).
  4. Register or refresh listener `(sender_node, sid)` in `store[h]` (if `store[h]` does not exist and `store.size() >= max_store_keys`, registration is silently skipped while still proceeding to Step 5; `src/dht.cpp:1496-1497`):
     - **New `(sender_node, sid)`:** Record `(time = now, query, version)`. If `store[h]` currently holds non-expired values matching `query.where`, immediately push them to `(sender_node, sid)` (via `UpdateValue` if `version >= 1`, or legacy `Reply` with `WANT4 | WANT6` closest nodes if `version == 0`; `src/dht.cpp:1502-1515`, `src/network_engine.cpp:148-170`).
     - **Existing `(sender_node, sid)`:** Update `listener.time = now` and overwrite `listener.query` (`src/dht.cpp:1519`, `src/listener.h:50-54`), without re-pushing existing values. *(Note: `listener.version` is not updated on refresh.)*
  5. Send `Reply` (`ListenConfirmation`) echoing `msg.tid` with `myid`, `sa`, and a fresh `token` for `from` (`src/network_engine.cpp:1369-1398`).

#### 3.2.7 `UpdateValue` (`update`, Request — Version $\ge 1$ Listener Notification)

- **Sender $\to$ Recipient:** Storage node holding an active `version >= 1` listener registration $\to$ subscribed peer (`src/network_engine.cpp:158`, `200`, `271`).
- **Purpose:** Reliably push newly stored/edited values, value refreshes, or value expirations to a subscriber with request/reply acknowledgement and retry.
- **Parameters (`src/network_engine.cpp:199-304`, `1475-1559`, `src/parsed_message.h:274-315`):**
  - Common request envelope with a **fresh `tid`** allocated by the storage node (distinct from `sid`), `myid`, `is_client`, `ua`.
  - `version` (`ve = 1`, required): Identifies versioned update request.
  - `sid` (`socket_id`, required, 32-bit `Tid`): The `sid` originally supplied by the subscriber in `Listen` (`src/network_engine.cpp:211`, `282`, `1528`).
  - `token` (required, opaque bytes): Fresh token issued by the storage node for the subscriber's `(IP, port)` (`src/dht.cpp:1396`, `1506`, `1564`, `2876`).
  - **Update Payload** (exactly one of three forms):
    1. *Added or Edited Values (`src/network_engine.cpp:1475-1559`):* `h` (key), `values` (split into multiple `UpdateValue` requests when cumulative payload exceeds `56 KiB` [`MAX_MESSAGE_VALUE_SIZE = 57344`], and within each request carried inline or via multi-part transfer), and conditional `created` (included iff `created < now`). *(Even if the subscriber registered a projected `Select`, `version >= 1` notifications carry complete `Value` records; `src/network_engine.cpp:157-160`.)*
    2. *Refreshed Value IDs (`src/network_engine.cpp:199-233`):* `refreshed_values` (list of 64-bit value IDs, split across multiple `UpdateValue` requests when necessary to fit datagram size limits). Key `h` is omitted because `sid` uniquely identifies the subscription at the listener.
    3. *Expired / Evicted Value IDs (`src/network_engine.cpp:270-304`):* `expired_values` (list of 64-bit value IDs, similarly batched with `h` omitted).
- **Recipient Processing (`src/network_engine.cpp:792-802`, `src/dht.cpp:665-693`):**
  1. Update peer record and (if `!msg.is_client`) routing table (`confirm = 1`).
  2. Look up open subscription channel `msg.sid` on `sender_node`:
     - If found: if `msg.token` is non-empty ($\le 64$ bytes), update that peer's cached search `token` **without** advancing `last_get_reply` (`src/dht.cpp:678-679`, `src/search.h:165-171`); apply `(values, refreshed_values, expired_values)` to that channel's per-peer value cache and reschedule its cache expiration timer (`src/dht.cpp:681-692`).
     - If not found (e.g., subscription already closed locally): ignore the update payload (`src/network_engine.cpp:795-799`).
  3. In **both** cases, **MUST** send a `Reply` (without token) echoing `msg.tid` (`src/network_engine.cpp:800`) so the storage node marks its `UpdateValue` request completed and stops retransmitting. *(If the subscriber disappears and all retries time out, standard request expiration marks the subscriber peer expired on the storage node; `src/network_engine.cpp:229`, `300`, `1555`.)*

#### 3.2.8 `Reply` (Response, and Legacy `version == 0` Value Push)

- **Sender $\to$ Recipient:** Request responder $\to$ requester (or storage node $\to$ `version == 0` listener).
- **Purpose:** Acknowledge and return results for a matched request (or push new values to a legacy `version == 0` subscription channel).
- **Parameters (`src/network_engine.cpp:818-830`, `885-910`, `1179-1250`, `1369-1398`, `1631-1658`, `src/parsed_message.h:316-346`):**
  - Common envelope: `network`, `tid` (**MUST** equal the request's `tid`, or `sid` for a legacy `version == 0` push), `id` (responder's Node ID), `is_client`, `ua`.
  - `sa` (required in all OpenDHT replies): Requester's reflexive IP address as observed by the responder (IP address only, with no port information; `src/network_engine.cpp:820-829`, `src/parsed_message.h:333-342`).
  - Variant-specific parameters:
    - *`Ping` reply:* Only `id` and `sa`.
    - *`FindNode` reply:* `token` (mandatory non-empty), `nodes4` and/or `nodes6` (lists of `(node_id, ip, port)` contact descriptors).
    - *`GetValues` reply / legacy `version == 0` push:* `token` (mandatory non-empty), `nodes4` and/or `nodes6`, and optional `fields` (when `Select` non-empty) or `values` / `value_parts` (when `Select` empty).
    - *`AnnounceValue` / `Refresh` reply:* `vid` (64-bit value ID, **MUST** be non-zero; `src/dht.cpp:1049`, `src/search.h:839`).
    - *`Listen` reply:* `token` (fresh token for listener).
    - *`UpdateValue` reply:* Only `id` and `sa` (`token` omitted; `src/network_engine.cpp:800`, `1382`).
- **Recipient Processing:** Matched via `(msg.id, from, msg.tid)` per Section 3.3; updates peer liveness, routing table (`confirm = 2`), reflexive address votes (`sa`), and consecutive auth-error counter (reset to `0` on `AnnounceValue`, `Listen`, or `Refresh` reply; `src/network_engine.cpp:701-703`), then executes the request's completion transition (Section 4.2.3).

#### 3.2.9 `Error` (Error Response)

- **Sender $\to$ Recipient:** Request recipient $\to$ requester when a request violates protocol preconditions or token authorization.
- **Purpose:** Signal request rejection without fulfilling the operation.
- **Parameters (`src/network_engine.cpp:1664-1695`, `src/parsed_message.h:243-255`):**
  - `network`, `tid` (**MUST** echo the offending request's `tid`), `is_client`, `ua`, and `id` (always included by OpenDHT; `src/network_engine.cpp:808`).
  - `error_code` (required, 16-bit unsigned integer) and `message` (diagnostic string):
    - `203` (`NON_AUTHORITATIVE_INFORMATION`): Sent when `h == 0` on `GetValues`, `Listen`, or `AnnounceValue`, or when any announced value has `vid == 0` (`src/dht.cpp:2621`, `2722`, `2766`, `2791`).
    - `401` (`UNAUTHORIZED`): Sent when `token` fails validation on `AnnounceValue`, `Listen`, or `Refresh` (`src/dht.cpp:2727`, `2772`, `2842`).
    - `404` (`NOT_FOUND`): Sent on `Refresh` when the recipient has no active storage record for key `h` (`src/dht.cpp:2851`).
- **Recipient Processing (`src/network_engine.cpp:678-697`, `src/dht.cpp:2553-2588`):**
  1. Match `msg.tid` against the peer's pending requests (or anonymous requests), update `peer.time = now`, `peer.reply_time = now`, `peer.expired = false`, remove `msg.tid` from the peer's pending requests, and offer non-client `peer` to the routing table with `confirm = 2` (`src/network_engine.cpp:665-670`).
  2. Act on **only** two `(error_code, request_type)` combinations (`src/network_engine.cpp:680-683`):
     - `error_code == 404` on `Refresh`: Cancel the `Refresh` request and immediately transmit a full `AnnounceValue` (`put`) for that value (`src/dht.cpp:544-552`).
     - `error_code == 401` on `AnnounceValue` or `Listen`: Increment `peer.auth_errors` (if `auth_errors > 3`, i.e., on the 4th consecutive auth error, mark the peer expired; `include/opendht/node.h:62-66`), clear `token` and `last_get_reply` for `peer` across **all** active searches in that address family, cancel pending `Listen` requests, subscription channels, and listen refresh timers on `peer`, mark its per-peer value caches `UNSYNCED`, and trigger `GetValues`/`FindNode` re-sync (`src/dht.cpp:2556-2582`).

> **Flagged Discrepancy — Unhandled `Error 401` on `Refresh` and `Error 203`:** Although a storage node sends `Error 401` when `Refresh` carries a stale token (`src/dht.cpp:2842`), the receiver's error filter (`src/network_engine.cpp:680-683`) handles `401` **only** for `AnnounceValue` and `Listen`, omitting `Refresh` (and omitting `203` altogether). Because step 1 has already removed `tid` from the peer's pending-request map while leaving the request's state `PENDING` (`src/node.cpp:91`, `src/network_engine.cpp:665`), an OpenDHT node receiving `Error 401` on `Refresh` (or `Error 203` on any request) neither flushes its stale token nor cancels the request; its retry timer keeps retransmitting the `Refresh` with the same `tid`—whose subsequent `Error 401` replies arrive as unmatched transactions—until retry exhaustion expires the peer. Whether an independent implementation should treat `401` on `Refresh` identically to `401` on `AnnounceValue`/`Listen` (flushing the token and re-probing) is left unsettled by this sender/receiver asymmetry, though doing so avoids unnecessary peer expiration across token rotations.

#### 3.2.10 `ValueUpdate` (One-Way Notification — Legacy `version == 0` Only)

- **Sender $\to$ Recipient:** Storage node $\to$ subscriber that registered `Listen` with `version == 0` (or omitted `version`) (`src/network_engine.cpp:187-198`, `258-269`).
- **Purpose:** Unacknowledged notification of refreshed (`refreshed_values`) or expired (`expired_values`) value IDs for a legacy listener. (New or edited values for `version == 0` are sent as unsolicited `Reply` messages carrying `tid = sid`; `src/network_engine.cpp:161-169`.)
- **Parameters:** `network`, `tid = sid`, `id`, `is_client`, `ua`, fresh `token`, and either `refreshed_values` or `expired_values`.
- **Recipient Processing (`src/network_engine.cpp:631-645`):** Look up open subscription channel `msg.tid` on `sender_node`. If absent, drop; if present, update `peer.time = now` and `peer.expired = false`, offer `peer` to the routing table (`confirm = 2`), refresh cached `token`, and apply `refreshed_values`/`expired_values` to the channel's value cache. Sends no reply.

> **Flagged Quirk — Legacy `version == 0` Status and `is_client` Bypass:** OpenDHT never originates `version == 0` `Listen` requests (`src/network_engine.cpp:1330`), yet retains responder and receiver support for `version == 0`. Moreover, `ValueUpdate` reception (`src/network_engine.cpp:636`) offers the sender to the routing table **without** checking `!is_client`, unlike request and `Reply` paths. Implementations **MUST** send `version = 1` on `Listen` so updates use acknowledged `UpdateValue` transactions.

#### 3.2.11 `ValueData` (One-Way Value Fragment Continuation)

- **Sender $\to$ Recipient:** Any sender of `Reply` (to `GetValues` or legacy push), `AnnounceValue`, or `UpdateValue` when the wire-encoding layer splits large or numerous values across multiple datagrams (`include/opendht/network_engine.h:397`, `src/network_engine.cpp:1110-1176`; OpenDHT fragments whenever a message carries $\ge 50$ values or $\ge 600$ encoded value octets).
- **Purpose:** Transfer multi-datagram value payloads without relying on IP-layer fragmentation.
- **Logical Mechanism:**
  - Instead of carrying complete values inline, the parent message (`Reply`, `AnnounceValue`, or `UpdateValue`) declares `value_parts: { value_index -> total_length }` (`0`-based `value_index`), and one or more `ValueData` continuation messages with the same `network` and `tid` carry `{ value_index -> (offset, fragment_octets) }` (`src/network_engine.cpp:1108-1176`, `src/parsed_message.h:104-114`). `ValueData` omits `id`, `is_client`, and `ua`. How each individual value is encoded into its `total_length` octets is defined by the separate wire encoding.
- **Recipient Reassembly Rules (`src/network_engine.cpp:509-622`, `1701-1710`, `src/parsed_message.h:131-177`):**
  1. Reassembly sessions are indexed by `(from, tid)` (`include/opendht/network_engine.h:408`).
  2. **Out-of-order and early arrival:** `ValueData` messages MAY arrive in any order, **including before the parent header message** (`tests/test_networkengine.cpp:95-146`). Early fragments arriving before the header are buffered up to **`64` fragments** (`RX_MAX_EARLY_PARTS`) and **`64 KiB`** (`RX_MAX_EARLY_BYTES = 65536`) per `(from, tid)` (`include/opendht/network_engine.h:394-395`, `src/network_engine.cpp:536-539`); excess early fragments are dropped. Creating a new session via either an early `ValueData` or a parent header is subject to inbound rate limiting (`src/network_engine.cpp:515`, `600`).
  3. **Fragment validation (`src/parsed_message.h:131-163`):** Once `value_parts` declarations are present, each fragment `(index, offset, data)` **MUST** satisfy: `index` is declared in `value_parts`, `index` is not yet complete, `data` is non-empty, `offset + length(data) <= total_length`, and `[offset, offset + length(data))` **does not overlap** any previously accepted range for `index`. Invalid, duplicate, out-of-bounds, or overlapping fragments are ignored without aborting the session (`tests/test_parsedmessage.cpp:36-210`).
  4. **Completion and Timeouts:** Once all declared values receive all `total_length` octets, each value is decoded, the `(from, tid)` session is erased, and the completed parent message enters normal protocol dispatch (`src/network_engine.cpp:65-89`). Any incomplete session is silently discarded if **`3 seconds`** (`RX_TIMEOUT`) elapse since its last accepted header/fragment or **`10 seconds`** (`RX_MAX_PACKET_TIME`) elapse since session creation (`include/opendht/network_engine.h:392-393`, `src/network_engine.cpp:1701-1710`).

---

### 3.3 Matching Replies, Errors, and Notifications to Outstanding State

When a complete non-`ValueData` message `msg` arrives from `from`, correlation proceeds as follows (`src/network_engine.cpp:49-63`, `626-729`):

1. **Expected-Reply Pre-Check for Fragmented `Reply` (`isExpectedReply`, `src/network_engine.cpp:49-63`):** Before allocating reassembly memory for a `Reply` with `value_parts`, the node checks whether either:
   - `anonymous_requests[msg.tid]` exists with `req.node.addr == from`, **or**
   - the peer cache **already** contains an entry for `(msg.id, from.family)` whose stored `addr == from` (exact IP **and** port match) and which holds either `pending_requests[msg.tid]` or `open_sockets[msg.tid]`.
   If neither holds, the fragmented `Reply` is dropped immediately.
2. **Peer Lookup (`src/network_engine.cpp:629`, `src/node_cache.cpp:94-110`):** Look up `(msg.id, from.family)` in the family's peer cache with `confirm = true`, creating the peer record if absent, unconditionally setting `peer.addr = from`, and updating `peer.is_client = msg.is_client`.
3. **Transaction Lookup for `Reply` and `Error` (`src/network_engine.cpp:646-663`):**
   - Look up `rsocket = peer.open_sockets[msg.tid]` and `req = peer.pending_requests[msg.tid]`.
   - If **both** are null, look up `msg.tid` in node-wide `anonymous_requests` where `anon_req.node.id == 0`:
     - If found: bind `req = anon_req`, set `req.node = peer`, and remove `msg.tid` from `anonymous_requests` *(note: this matches by `msg.tid` alone without checking `from == anon_req.node.addr` for unfragmented replies; `src/network_engine.cpp:651-655`)*.
     - If not found: mark `peer.received(now, null)` (`time = now`, `expired = false`), offer non-client `peer` to routing table with `confirm = 1`, and **discard `msg`** (`src/network_engine.cpp:656-662`).
   - If `req` or `rsocket` was matched: call `peer.received(now, req)` (setting `time = now`, `expired = false`, and—when `req != null`—setting `reply_time = now` and **removing `msg.tid` from `peer.pending_requests`**; `src/node.cpp:85-93`), offer non-client `peer` to routing table with `confirm = 2`, and record `msg.sa` in reflexive address tracking (`src/network_engine.cpp:665-669`).
   - If `req != null` and `req.state` is already `CANCELLED`, `EXPIRED`, or `COMPLETED`, stop (`src/network_engine.cpp:671-675`); otherwise dispatch `Reply` (`req` takes precedence over `rsocket` if both existed) or `Error`.
4. **Channel Lookup for Listener Notifications:**
   - `UpdateValue` (`ve >= 1`): Treated as an inbound request; looks up `peer.open_sockets[msg.sid]` and always replies echoing `msg.tid` (`src/network_engine.cpp:792-801`).
   - `ValueUpdate` (`ve == 0`): Looks up `peer.open_sockets[msg.tid]`; drops if absent (`src/network_engine.cpp:631-634`).

---

## 4. Node State and Transitions

### 4.1 Minimum Logical State

An implementation need not mirror OpenDHT's object hierarchy, threads, or data structures, provided it maintains the following logical state across three distinct lifetimes.

#### 4.1.1 Node-Wide State (Lifetime: Node Process)

1. **Identity & Mode:** Non-zero 160-bit `myid`; 32-bit `network`; booleans `is_client`, `is_bootstrap`, `public_stable`, `maintain_storage` (default `false` in core config, `include/opendht/callbacks.h:113`, `src/dht.cpp:2024`; `include/opendht/dht.h:444-446`).
2. **Token Issuing State:** Current and previous token-generation secrets, rotated periodically (`src/dht.cpp:1649-1656`).
3. **Bootstrap State:** Ordered list of configured bootstrap `(host, service)` endpoints; `bootstrap_period` (initial `10 s`, max `24 h`); `bootstrap_pending` boolean; optional `bootstrap_timer` (`include/opendht/dht.h:368`, `407-410`, `src/dht.cpp:28`, `2272-2319`).
4. **Per-Address-Family Overlay Plane (`IPv4` and/or `IPv6`):**
   - **Overlay Status** derived from current state (`src/dht.cpp:32-66`):
     - `Connected`: at least one bucket contains a peer with `is_good(now) == true`;
     - `Connecting`: no bucket contains a good peer, **and** (`pending_pings > 0`, or at least one bucket contains a peer with `!expired`, or `bootstrap_timer` is active with `bootstrap_pending == true`);
     - `Disconnected`: otherwise.
   - **Routing Table (`buckets`):** Ordered contiguous partition of $[0, 2^{160})$ into buckets $B_0, B_1, \dots, B_{m-1}$ where $B_0.\text{first} = 0$ and $B_i$ covers $[B_i.\text{first}, B_{i+1}.\text{first})$ (with $B_{m-1}$ extending to $2^{160}$). Each bucket holds:
     - `nodes`: up to `8` (`TARGET_NODES`) distinct non-client peer records;
     - `cached`: at most 1 replacement peer record;
     - `time`: timestamp of last `confirm == 2` message from a peer in $B_i$ (initially unset/`min_time`).
     Table-wide `grow_time` records when the bucket containing `myid` last saw activity or connectivity reset (`include/opendht/routing_table.h:16-66`, `src/routing_table.cpp:208`).
   - **Peer Table:** Shared per-family index of known peers `(id, family)` so all buckets, searches, and pending transactions in a family reference the same per-peer state (`include/opendht/node_cache.h:31-67`).
   - **Reflexive Address Votes (`reported_addr`):** Up to 32 distinct global unicast IPs of that family reported via `sa`, ordered by descending vote count (`src/dht.cpp:211-240`).
   - **Active Searches (`searches`):** Per-key lookup state `key -> search`, bounded by `max_searches = 2^{20}` (`include/opendht/dht.h:355`, `src/dht.cpp:876`).
5. **Transport & Screening State:**
   - `anonymous_requests`: `tid -> request` for outbound `Ping`s whose target Node ID is `0` (`include/opendht/network_engine.h:411`).
   - `blacklist`: Set of banned `(IP, port)` endpoints (`include/opendht/network_engine.h:418`).
   - `partial_messages`: `(from, tid)` multi-part reassembly sessions (`include/opendht/network_engine.h:412`).
   - Inbound rate-limiter timestamp windows (global and per source endpoint; `include/opendht/network_engine.h:420-423`).
6. **Local Key-Value & Subscription Store (`store`):**
   - Up to `max_store_keys` (default $2^{30}$) key records (`include/opendht/dht.h:352`), each holding:
     - `values`: up to `65536` stored value entries `(value, created, expiration, expiration_timer, quota_owner_ip)` (`src/storage.h:73-94`, `256`);
     - `maintenance_time`: next replication check (`now + 10 min` on creation; `src/storage.h:97`, `src/dht.cpp:1445-1448`);
     - `remote_listeners`: `(peer, sid) -> (time, query, version)` (`src/storage.h:106`);
     - `local_listeners`: local subscriber registrations (`src/storage.h:107`).
   - Remote storage byte accounting grouped by **source IP address (ignoring UDP port)** (`include/opendht/dht.h:417`), capped across all remote IPs at `max_store_size` (default `64 MiB`; `include/opendht/callbacks.h:177`), separate from `max_local_store_size` (default unlimited; `include/opendht/callbacks.h:176`).

#### 4.1.2 Per-Peer State (Lifetime: Peer Table Entry per `(id, family)`)

For each known peer `(id, family)` (`include/opendht/node.h:33-163`, `src/node.cpp:35-140`):

- `addr`: Current UDP `(IP, port)`.
- `is_client`: Boolean.
- `time`: Monotonic timestamp of last received packet from this peer—or `now` when first inserted into a search (`src/search.h:892`; initially `min_time`).
- `reply_time`: Monotonic timestamp of last **matched `Reply` or `Error`** to an outgoing request (initially `min_time`).
- `expired`: Boolean failure flag (initially `false`).
- `auth_errors`: Consecutive `Error 401` count (`0..4`; resets to `0` on `Reply` to `AnnounceValue`, `Listen`, or `Refresh`).
- `tid_counter` / `sid_counter`: Wrapping non-zero 32-bit counters.
- `pending_requests`: Active outbound requests `tid -> request`.
- `open_sockets`: Open inbound subscription channels `sid -> channel`.

**Derived Peer Predicates (`include/opendht/node.h:69-77`, `src/node.cpp:36-40`):**
- `is_expired`: `expired == true`.
- `is_old(now)`: `time + 10 min < now`.
- `is_good(now)`: `!expired && reply_time >= now - 120 min && time >= now - 10 min`.
- `is_dubious(now)`: `!expired && !is_good(now)`.
- `is_removable(now)`: `expired && is_old(now)` (eligible for eviction when pruning the peer table; `src/node_cache.cpp:114-125`).

#### 4.1.3 Per-Operation and Per-Search State (Lifetime: Active Lookup / Announce / Listen + Idle Retention)

1. **Outgoing Request (`src/request.h:35-146`):**
   - `tid`, `type`, `peer`, `state` $\in \{\text{PENDING}, \text{COMPLETED}, \text{EXPIRED}, \text{CANCELLED}\}$, `attempt_count` (initial `0`), `attempt_duration` (initial `500 ms`), `last_try` (initial `min_time`), `reply_time`, `retry_timer`.
2. **Per-Key Search per `(key, family)` (`src/search.h:470-560`):**
   - `key`, `af` (family), `done` (`bool`), `expired` (`bool`), `step_time`, `refill_time`, `step_timer`.
   - `nodes`: Frontier of search-peer entries sorted strictly by ascending `d(peer.id, key)`, retaining up to `14` (`SEARCH_NODES`) **non-bad** entries (`is_bad = peer.expired || candidate`; bad entries remain without counting toward the 14-slot target until displaced or cleared; `src/search.h:429`, `872-955`).
   - `gets`: Active `Get` / `Query` operations `(query, filter)`.
   - `announces`: Active `Put` operations `(value, permanent, created)`.
   - `listeners`: Active `Listen` queries `(query, filter)`.
   - **Shared Subscription Cache:** Per distinct `Listen` query, a reference-counted merged value cache across the subscribed peers' per-peer caches (tracking `ref_count` per value ID, `synced_nodes / total_nodes`, `last_removed` timestamp, and a `60 s` `op_expiration_timer` after the last local subscriber cancels; `src/op_cache.h:104-215`, `src/op_cache.cpp:25-135`).
3. **Per-Search-Peer Entry (`sn`) within a Search (`src/search.h:50-435`):**
   - `peer`, `candidate` (`bool`: `true` if unconfirmed referral while the search has active `gets`/`announces`/`listeners`, or after Attempt 1 soft-timeout; `src/search.h:904`, `src/dht.cpp:331`).
   - `token` (cached write token $\le 64$ bytes), `last_get_reply` (timestamp of last `FindNode`/`GetValues` reply), `sync_timer`.
   - `get_requests` (`Query -> request`), `pagination_requests` (`Query -> set<request>`), `probe_request` (for permanent `put` `SELECT id, seq`).
   - `acked` (`vid -> (request, refresh_time, refresh_timer)`).
   - `listen_state` (`Query -> (per_peer_value_cache [max 4096 values, SYNCED/UNSYNCED], sid, request, refresh_timer, cache_expire_timer)`).

**Derived Search Predicates (`src/search.h:139-275`, `974-1052`):**
- `sn.is_synced(now)`: `!peer.expired && !token.empty() && last_get_reply >= now - 10 min`.
- `sn.can_get(now, update, q)`: `!peer.expired && (now > last_get_reply + 10 min || token.empty() || update)` and no `get_requests` entry is already pending (or completed when `!update`) that satisfies `q` (`src/search.h:158-218`).
- `sr.sync_level(now)`: Count of consecutive non-bad entries from the front of `sr.nodes` (up to `8`) satisfying `sn.is_synced(now)`.
- `sr.is_synced(now)`: At least 1 non-bad entry exists in `sr.nodes`, **and** the first `min(non_bad_count, 8)` non-bad entries all satisfy `sn.is_synced(now)`.
- `sr.pre_synced(now)`: `sr.sync_level(now) > 1` (`src/dht.cpp:758-760`).
- `sr.is_done(get)`: At least 1 non-bad entry exists (when synced) and for each of the first `min(non_bad_count, 8)` non-bad entries, `sn.is_synced(now)` holds and all `get_requests` and `pagination_requests` for `get` have completed or expired (`src/search.h:242-265`, `1022-1035`).
- `sr.is_announced(vid)`: At least 1 non-bad entry exists, and each of the first `min(non_bad_count, 8)` non-bad entries has `acked[vid].request.state == COMPLETED` (`src/search.h:267-273`, `1037-1051`).

---

### 4.2 State Transition Rules

Every transition below uses the form: **state and guard $\to$ event $\to$ state changes, messages sent, timer changes**.

#### 4.2.1 Local Operation Requests

- **`h == 0` $\to$ local `Get`, `Query`, `Put`, or `Listen` requested $\to$**
  - *State changes:* Immediately fail the local operation (`done = false` / invalid token `0`).
  - *Messages sent:* None.
  - *Timer changes:* None (`src/dht.cpp:979`, `1070`, `1157`, `1225`).

- **`h != 0`, local `store[h]` holds matching non-expired values $\to$ local `Get(h, filter, where)` requested $\to$**
  - *State changes:* Deliver local matches to caller; if caller stops early, complete operation (`done = true`), else continue to per-family search transitions below (`src/dht.cpp:1163-1171`).
  - *Messages sent:* None.
  - *Timer changes:* None.

- **`h != 0`, `searches[af][h]` has a synced shared subscription cache (`synced_nodes == total_nodes > 0`) whose `Where` satisfies the request $\to$ local `Get` evaluated on family `af` $\to$**
  - *State changes:* Deliver matching cached values to caller and mark family `af` sub-get succeeded (`ok_af = true`) (`src/search.h:591-598`, `src/op_cache.cpp:259-284`).
  - *Messages sent:* None.
  - *Timer changes:* None.

- **`h != 0`, no synced subscription cache satisfies the request on running family `af` $\to$ local `Get(h, filter, where)` or `Query(h, q)` evaluated on `af` $\to$**
  - *State changes:* Create or reuse `sr = searches[af][h]` (`done = false`, `expired = false`), seed `sr.nodes` from peer table with up to 14 closest non-expired non-client peers (`candidate = true` if `reply_time < now - 120 min` or `time < now - 10 min`), record `get` in `sr.gets` (`src/dht.cpp:868-941`, `1173-1219`). (Overall dual-stack operation completes with `ok4 || ok6` once all active families finish.)
  - *Messages sent:* Up to `4` (`MAX_REQUESTED_SEARCH_NODES`) initial `GetValues` requests per Section 4.2.2 (`SELECT id WHERE <where>` for unprojected `Get`, or `q` directly for projected `Query`).
  - *Timer changes:* Arm `retry_timer` on each sent request; schedule `sr.step_timer` at `now`.

- **`h != 0`, value size $\le 65536$ octets $\to$ local `Put(h, val, created, permanent)` requested $\to$**
  - *State changes:* If `val.id == 0`, assign random non-zero 64-bit `val.id` (`src/dht.cpp:1071-1079`). Clamp `created = min(created, now)`. Store `val` in `store[h]` (infinite local lease if `permanent`, else `created + type.expiration`, unless `max_local_store_size` would be exceeded), notifying local/remote subscribers on `h` (`src/dht.cpp:1103`, `1453-1461`). On each running family `af`, create/reuse `sr = searches[af][h]` (`done = false`, `expired = false`), seed `sr.nodes`, and insert/update `Announce(val, permanent, created)` in `sr.announces` (clearing per-peer `acked[val.id]` if `val` changed; `src/search.h:657-660`).
  - *Messages sent:* Push `UpdateValue` (or legacy `Reply`) to any existing remote subscribers on `store[h]`; search messages deferred to `sr.step_timer`.
  - *Timer changes:* Arm `expiration_timer` on `store[h][val.id]` (if `!permanent`), `maintenance_time = now + 10 min` on `store[h]` (if `maintain_storage` and `store[h]` is new), and `sr.step_timer` at `now` (`src/dht.cpp:954`, `1446-1476`).

- **`vid != 0`, active local/search state for `(h, vid)` $\to$ local `CancelPut(h, vid)` requested $\to$**
  - *State changes:* Remove `(h, vid)` from `store[h]` *(note: local removal here does not push `expired_values` to remote subscribers; `src/dht.cpp:1352`)*, erase `Announce(vid)` from `searches[af][h].announces`, and cancel any pending `acked[vid].request` on peers (`src/search.h:762-775`).
  - *Messages sent:* None.
  - *Timer changes:* Cancel `store[h][vid].expiration_timer` and all per-peer `acked[vid].refresh_timer`s.

- **`h != 0` $\to$ local `Listen(h, filter, where)` requested $\to$**
  - *State changes:* Register local subscriber on `store[h]` (delivering existing local matches immediately); on each running family `af`, create/reuse `sr = searches[af][h]`, seed `sr.nodes`, attach subscriber to a compatible or new shared subscription cache entry and `sr.listeners` (`src/dht.cpp:958-1009`, `src/op_cache.cpp:197-229`).
  - *Messages sent:* None until `sr.step_timer` fires.
  - *Timer changes:* Cancel any `op_expiration_timer` on a reused shared subscription cache; schedule `sr.step_timer` at `now`.

- **Active local subscription `token` on `h` $\to$ local `CancelListen(h, token)` requested $\to$**
  - *State changes:* Remove local subscriber from `store[h]` and from each family's shared subscription cache, setting `last_removed = now` while **keeping remote `Listen` channels open** (`src/dht.cpp:1014-1035`, `src/op_cache.h:141-145`).
  - *Messages sent:* None.
  - *Timer changes:* Schedule `sr.op_expiration_timer` at `min(existing, now + 60 s)` (`src/search.h:624-648`).

- **Running family `af` $\to$ `ConnectivityChanged(af)` triggered $\to$**
  - *State changes:* Clear `reported_addr[af]`; set `buckets.grow_time = now` and reset `time = min_time` on all buckets and bucket peers; across the `af` peer table, set `expired = false` on all peers and fail/clear all `pending_requests`; if `af` status is now `Disconnected`, set `bootstrap_pending = true` (`src/dht.cpp:1637-1646`, `src/node_cache.cpp:128-140`).
  - *Messages sent:* None immediately (scheduled timers fire at `now`).
  - *Timer changes:* Reschedule all active `listen_state` refresh timers in `searches[af]` to `now`, `confirm_nodes_timer` to `now`, and (if `Disconnected`) `bootstrap_timer` to `now`.

- **`maintain_storage == true` and `store` holds non-expired values $\to$ graceful `Shutdown` requested $\to$**
  - *State changes:* Initiate forced replication (`force = true`) on every stored key `h`, deferring final shutdown completion until all resulting requests complete or expire (`src/dht.cpp:70-120`, `2177-2212`).
  - *Messages sent:* `FindNode` / `AnnounceValue` to the 8 closest good peers per key.
  - *Timer changes:* Arm request `retry_timer`s and search `step_timer`s for each replicated key.

---

#### 4.2.2 Search Step and Outgoing Request Transmission

- **`!sr.expired && !sr.done` and (`sr.is_synced(now)` or `sr.pre_synced(now)`) $\to$ `sr.step_timer` fires (`searchStep`) $\to$**
  - *State changes:* Let `width = sr.is_synced(now) ? 8 : sr.sync_level(now) - 1` (`src/dht.cpp:762-763`). Close `sid` channels, clear per-peer value caches, and erase `listen_state` on any peer beyond the first `4` (`LISTEN_NODES`) non-bad nodes (`src/dht.cpp:768-776`, `src/search.h:381-394`). Allocate `sid` channels for unsent `sr.listeners` on the first `min(4, width)` non-bad synced nodes. When `sr.is_synced(now)`: complete and erase any `a` in `sr.announces` (removing `a` if `!a.permanent`) satisfying `sr.is_announced(a.value.id)`, complete and erase any `g` in `sr.gets` satisfying `sr.is_done(g)`, and set `sr.done = true` if `gets`, `announces`, and `listeners` are all empty (`src/dht.cpp:486-507`, `797-805`).
  - *Messages sent:* `Listen(ve = 1, sid, token)` to each of the first `min(4, width)` non-bad synced nodes whose `listen_state` is unsent or satisfies `reply_time + listen_expire <= now + 1 s` (`src/dht.cpp:694-712`, `src/search.h:413-418`); for each `a` in `sr.announces` across the first `width` non-bad synced nodes, send `AnnounceValue` (if `!a.permanent` and `acked[vid]` empty) or `GetValues(SELECT id, seq WHERE id = vid)` probe (if `a.permanent`, no probe pending, and `acked[vid]` empty or `refresh_time <= now`; `src/dht.cpp:585-646`).
  - *Timer changes:* Arm `retry_timer` on each newly sent `Listen`, `AnnounceValue`, or probe `GetValues`.

- **`!sr.done` and `< 4` non-bad nodes in `sr.nodes` have an in-flight `FindNode`/`GetValues`/pagination/probe request $\to$ frontier solicitation runs (`src/dht.cpp:396-464`, `808-829`) $\to$**
  - *State changes:* If non-bad node count `< 14`, `now - sr.refill_time >= 10 min`, and `|sr.nodes| < 25`, refill `sr.nodes` from the peer table (`src/dht.cpp:808-810`). Record new requests in `sn.get_requests` up to `4` concurrent non-bad nodes.
  - *Messages sent:* Scanning `sr.nodes` in XOR order (including `candidate` entries only while `< 8` non-bad entries exist; `src/dht.cpp:415`), for each `sn` satisfying `can_get`: send `FindNode(target = sr.key)` if `sr.gets` is empty, `GetValues(h = sr.key, query)` if `sr.gets` requests a non-empty `Select` projection, or paginated index `GetValues(h = sr.key, SELECT id WHERE <where>)` if `sr.gets` requests full values (`src/dht.cpp:387-393`, `430-453`).
  - *Timer changes:* Arm `retry_timer` on each transmitted request.

- **`!sr.done` and leading consecutive bad entries in `sr.nodes` $\ge \min(|\text{sr.nodes}|, 25)$ (including $|\text{sr.nodes}| == 0$) $\to$ end-of-step exhaustion check (`src/dht.cpp:831-835`) $\to$**
  - *State changes:* Set `sr.expired = true`, clear `sr.nodes`, fail and remove all `sr.gets` and non-permanent `sr.announces` (`done = false`), retain permanent `announces` and `listeners` (`sr.done = true` iff both are empty; `src/search.h:783-818`), and if `!public_stable`, execute `ConnectivityChanged(sr.af)`.
  - *Messages sent:* Any bootstrap `Ping`s triggered by `ConnectivityChanged`.
  - *Timer changes:* Timers updated per `ConnectivityChanged` if `!public_stable`.

- **New request `req` in `PENDING` (`attempt_count = 0`, `attempt_duration = 500 ms`) $\to$ initial transmission (`src/network_engine.cpp:347-403`) $\to$**
  - *State changes:* Insert `req` into `peer.pending_requests[tid]` (or `anonymous_requests[tid]` if `peer.id == 0`). If OS datagram send fails with `ENETUNREACH`, `EHOSTUNREACH`, `EAFNOSUPPORT`, `EPIPE`, or `EPERM`, immediately expire `peer` (`expired = true`, failing all pending requests and closing `open_sockets`); else if send succeeds (`!= EAGAIN`), set `req.last_try = now`, `req.attempt_count = 1`, `req.attempt_duration = 1000 ms + U[0 ms, 250 ms]`.
  - *Messages sent:* 1 UDP datagram (with neighbor-reachability confirmation hint set iff `peer.reply_time >= now - 15 s`; `src/network_engine.cpp:361`).
  - *Timer changes:* Unless `peer` expired on send error, schedule `req.retry_timer` at `req.last_try + req.attempt_duration` (`src/network_engine.cpp:381`).

---

#### 4.2.3 Message Receipt Transitions

- **Peer contact `(id, addr)` observed from direct packet (`confirm` $\in \{1, 2\}$) or referral (`confirm == 0`) $\to$ peer & routing-table update (`src/node_cache.cpp:94-110`, `src/routing_table.cpp:191-252`, `src/dht.cpp:243-257`) $\to$**
  - *State changes:*
    - Update `peer.addr = addr` iff `confirm >= 1` **or** `peer` is newly created **or** `peer.is_old(now)` (`time + 10 min < now`); if `confirm >= 1`, update `peer.is_client = msg.is_client`.
    - If `!peer.is_client`, let `B` be the bucket containing `peer.id` and `was_empty` be whether the routing table had 0 peers:
      - If `confirm == 2`, set `B.time = now`.
      - If `peer` is already in `B.nodes`: if `confirm >= 1`, offer `peer` to active searches needing `< 14` non-bad nodes.
      - Else if `|B.nodes| < 8`: prepend `peer` to `B.nodes`, update `grow_time = now` if `B` contains `myid`, and offer `peer` to active searches.
      - Else if `B.nodes` contains an `expired` peer: replace the first `expired` entry with `peer` and offer `peer` to active searches.
      - Else if `(B contains myid || (is_bootstrap && depth(B) < 6)) && (all 8 in B.nodes are good || |buckets| == 1)`: split `B` at its midpoint, clear `B.cached`, and recursively insert `peer`.
      - Else: if `confirm != 0 || B.cached == null`, set `B.cached = peer`.
  - *Messages sent:* When `|B.nodes| == 8` with no expired entry, send `Ping` to the **first** `!is_good(now)` peer in `B.nodes` having no `pending_requests`; if `B` splits while `B.cached != null`, also send `Ping` to `B.cached` (`src/routing_table.cpp:221-239`).
  - *Timer changes:* If `was_empty` and `peer` entered `B.nodes`, reschedule `confirm_nodes_timer` to `now + 1 s` (`src/dht.cpp:253`); if `peer` entered any search, schedule that search's `step_timer` at `now`; arm `retry_timer` on any triggered `Ping`.

- **Valid inbound request (`Ping`, `FindNode`, `GetValues`, `AnnounceValue`, `Refresh`, `Listen`, `UpdateValue`) passes Section 3.1.2 ingress checks $\to$ request received $\to$**
  - *State changes:* Set `peer.time = now`, `peer.expired = false`, apply peer/routing update above (`confirm = 1`), and mutate storage, listener, or per-peer value-cache state as specified for that message in Sections 3.2.1–3.2.7.
  - *Messages sent:* Corresponding `Reply` or `Error` echoing `msg.tid` (plus immediate `UpdateValue`/legacy push on new `Listen` with stored matches, or subscriber notifications on `AnnounceValue`/`Refresh`).
  - *Timer changes:* Arm/update storage `expiration_timer`, `maintenance_time`, or subscriber `cache_expire_timer` as applicable.

- **Pending `FindNode` or `GetValues` request `req` on `peer`, `Reply` carries empty `token` $\to$ matched `Reply` received $\to$**
  - *State changes:* `req.state = COMPLETED`; **insert `peer.addr` into `blacklist` and expire `peer`** (`expired = true`, failing all pending requests and closing `open_sockets`); discard reply payload (`src/dht.cpp:2704-2714`, `src/network_engine.cpp:455-459`).
  - *Messages sent:* Solicit replacement search peers (`FindNode`/`GetValues`) if `< 4` in flight.
  - *Timer changes:* Schedule `sr.step_timer` at `now`.

- **Pending `FindNode` or `GetValues` request `req` on `peer`, `Reply` carries non-empty `token` $\to$ matched `Reply` received (`src/dht.cpp:297-321`, `337-393`, `604-649`, `2640-2716`) $\to$**
  - *State changes:* Set `peer.time = now`, `peer.reply_time = now`, `peer.expired = false`, remove `tid` from `peer.pending_requests`, set `req.state = COMPLETED`, update bucket (`confirm = 2`) and `reported_addr` (`sa`). In `sr.nodes`, set `sn.candidate = false`, `sn.last_get_reply = now`, store `token` (if $\le 64$ octets), and insert all valid non-blacklisted `nodes4`/`nodes6` referrals (`confirm = 0`, `candidate = sr.is_active()`). Deliver any returned `values` or `fields` to matching `sr.gets`.
  - *Messages sent:*
    - If `req` was a pagination index query (`SELECT id`) and `fields` is non-empty: send one `GetValues(h = sr.key, WHERE id = vid)` per unseen non-zero `vid` (`src/dht.cpp:355-383`).
    - If `req` was a permanent-put probe (`SELECT id, seq WHERE id = vid`): send `AnnounceValue` (omitting `created`) if `vid` is absent or `remote_seq < local_seq`, else send `Refresh(h, vid, sn.token)` (`src/dht.cpp:526-638`).
    - Solicit next unqueried peers in `sr.nodes` up to concurrency `4`.
  - *Timer changes:* Schedule `sn.sync_timer` at `now + 10 min` and `sr.step_timer` at `now`; arm `retry_timer` on each newly sent request.

- **Pending `AnnounceValue` or `Refresh` request `req` on `peer` $\to$ matched `Reply(vid)` received (`src/dht.cpp:515-543`, `2896-2903`) $\to$**
  - *State changes:* `peer.auth_errors = 0`, `peer.time = now`, `peer.reply_time = now`, `req.state = COMPLETED`, bucket updated (`confirm = 2`); if `permanent`, set `sn.acked[vid].refresh_time = now + type.expiration`; if `vid != 0` and `sr.is_synced(now)` and `sr.is_announced(vid)`, complete one-shot/initial `Put` callbacks and erase non-permanent `Announce`.
  - *Messages sent:* Solicit next unqueried search peers if `< 4` in flight.
  - *Timer changes:* If `permanent`, schedule `sn.acked[vid].refresh_timer` at `(now + type.expiration) - 10 s`; schedule `sr.step_timer` at `now`.

- **Pending `Listen` request `req` on `peer` $\to$ matched `Reply(token)` received (`src/dht.cpp:699-712`, `2740-2755`) $\to$**
  - *State changes:* `peer.auth_errors = 0`, `peer.time = now`, `peer.reply_time = now`, `req.state = COMPLETED`, bucket updated (`confirm = 2`); transition `sn.listen_state[q]` cache to `SYNCED` (enabling the `+ type.expiration` grace window and incrementing `synced_nodes`); if `token` non-empty ($\le 64$ octets), update `sn.token` without changing `sn.last_get_reply`.
  - *Messages sent:* Solicit next unqueried search peers if `< 4` in flight.
  - *Timer changes:* Schedule `sn.listen_state[q].refresh_timer` at `now + (public_stable ? 5 min : 30 s) - 10 s` and `sr.step_timer` at `now`.

- **Pending `Refresh` request `req` on `peer` $\to$ matched `Error 404` received (`src/network_engine.cpp:680-686`, `src/dht.cpp:544-552`) $\to$**
  - *State changes:* `peer.time = now`, `peer.reply_time = now`, `req.state = CANCELLED`, bucket updated (`confirm = 2`), replace `sn.acked[vid].request` with a new `AnnounceValue` request.
  - *Messages sent:* `AnnounceValue(h, val, sn.token)` (omitting `created`).
  - *Timer changes:* Arm `retry_timer` on the new `AnnounceValue` request.

- **Pending `AnnounceValue` or `Listen` request `req` on `peer` $\to$ matched `Error 401` received (`src/network_engine.cpp:680-687`, `src/dht.cpp:2553-2582`) $\to$**
  - *State changes:* `peer.time = now`, `peer.reply_time = now`, bucket updated (`confirm = 2`); increment `peer.auth_errors` (if `> 3`, expire `peer` completely); across all searches in `peer`'s family, clear `sn.token` and `sn.last_get_reply = min_time`, cancel pending `Listen` requests, close `sid` channels, and set `sn.listen_state` caches to `UNSYNCED`.
  - *Messages sent:* `FindNode` / `GetValues` to re-acquire a fresh token on affected searches.
  - *Timer changes:* Cancel `sn.listen_state` refresh timers; schedule `sr.step_timer` at `now` on affected searches; arm `retry_timer` on re-sync requests.

---

#### 4.2.4 Timer Expiry Transitions

- **`req.state == PENDING && req.attempt_count == 1` $\to$ `req.retry_timer` fires at `now` (`src/network_engine.cpp:354-383`, `src/dht.cpp:324-334`) $\to$**
  - *State changes:* Keep `req` in `peer.pending_requests[tid]`; if `req` is a search `FindNode`/`GetValues`/pagination/probe request, set `sn.candidate = true`; advance `req.attempt_count = 2`, `req.last_try = now`, `req.attempt_duration = 2 * d_1 + U[0 ms, 250 ms]`.
  - *Messages sent:* Retransmit `req` (Attempt 2), plus up to 1 additional parallel search query if marking `sn.candidate = true` freed a concurrency slot.
  - *Timer changes:* Reschedule `req.retry_timer` at `now + req.attempt_duration`; if search request, schedule `sr.step_timer` at `now`.

- **`req.state == PENDING && req.attempt_count == 2` $\to$ `req.retry_timer` fires at `now` (`src/network_engine.cpp:358-383`) $\to$**
  - *State changes:* Advance `req.attempt_count = 3`, `req.last_try = now`, `req.attempt_duration = 2 * d_2 + U[0 ms, 250 ms]`.
  - *Messages sent:* Retransmit `req` (Attempt 3).
  - *Timer changes:* Reschedule `req.retry_timer` at `now + req.attempt_duration`.

- **`req.state == PENDING && req.attempt_count >= 3 && now > req.last_try + req.attempt_duration` $\to$ `req.retry_timer` fires (`src/request.h:119-122`, `src/network_engine.cpp:349-354`, `src/node.cpp:104-112`) $\to$**
  - *State changes:* Set `peer.expired = true`; transition **every** request in `peer.pending_requests` to `EXPIRED`, clear `peer.pending_requests`, close all `peer.open_sockets` (marking any `sn.listen_state` caches `UNSYNCED`), and remove `req.tid` from `anonymous_requests` if `peer.id == 0`.
  - *Messages sent:* None immediately (scheduled `step_timer`s solicit next peers).
  - *Timer changes:* Cancel `sn.listen_state` refresh timers on `peer`; schedule `sr.step_timer` at `now` on every search awaiting `peer`.

> **Flagged Edge Case — Exact-Tick Inequality on Final Request Timeout (`src/request.h:121`):** Final expiration tests strict inequality `now > last_try + attempt_duration` (`>`), whereas `retry_timer` is scheduled for `last_try + attempt_duration` (`src/network_engine.cpp:381`) and timers fire whenever `deadline <= now` (`include/opendht/scheduler.h:93`). Under continuous real-time clocks, wakeup occurs strictly after the deadline, expiring after **3 transmissions**. Under discrete or exact-deadline stepping (`now == last_try + attempt_duration`), the strict `>` check is `false` on Attempt 3's deadline, causing a **4th transmission** (`attempt_count = 4`) before expiring on the following deadline.

- **`!sr.done` $\to$ `sn.sync_timer` (`last_get_reply + 10 min`), `sn.acked[vid].refresh_timer`, or `sn.listen_state[q].refresh_timer` fires $\to$**
  - *State changes:* Trigger `searchStep(sr)` (`src/dht.cpp:317`, `520`, `539`, `708`).
  - *Messages sent:* `FindNode`/`GetValues` (if sync expired), `GetValues(SELECT id, seq)` probe (if permanent announce refresh due), or `Listen` (if listen refresh due).
  - *Timer changes:* Arm `retry_timer` on transmitted requests.

- **Per-peer subscription cache holds values with `(status == SYNCED ? expiration + type.expiration : expiration) <= now` $\to$ `cache_expire_timer` fires (`src/value_cache.h:61-101`) $\to$**
  - *State changes:* Erase expired values from that per-peer cache and decrement `ref_count` in the shared subscription cache, notifying local subscribers of expiration **only** when `ref_count` reaches `0` (`src/op_cache.cpp:96-119`).
  - *Messages sent:* None.
  - *Timer changes:* Reschedule `cache_expire_timer` for the earliest remaining effective expiration in that per-peer cache.

- **Shared subscription cache has no local subscribers and `last_removed + 60 s < now` $\to$ `sr.op_expiration_timer` fires (`src/op_cache.h:154-158`, `src/search.h:630-642`) $\to$**
  - *State changes:* Destroy that shared subscription cache, remove its query from `sr.listeners`, close corresponding `sid` channels and clear `listen_state` across all `sr.nodes`.
  - *Messages sent:* None (remote storage nodes time out the unrefreshed listeners after `10 min`).
  - *Timer changes:* Cancel associated per-peer `refresh_timer`s and `cache_expire_timer`s; reschedule `sr.op_expiration_timer` if other cancelled caches remain.

- **Node-wide background timers (`confirm_nodes_timer`, `maintenance_time`, `bootstrap_timer`, `expire_timer`, `rotate_secrets_timer`, `partial_messages` timers) $\to$ timer fires $\to$**
  - *State, message, and timer changes:* Executed per the complete timer table in Section 6.2.

---

### 4.2.5 Late, Duplicate, and Unmatched Replies

Because datagrams may be delayed past retry timers or duplicated in flight, four non-trivial arrival cases arise (`src/network_engine.cpp:586-729`, `src/node.cpp:85-112`):

1. **Reply Arrives After Soft Timeout (Attempt 1 timed out, `attempt_count` is `2` or `3`, `req.state == PENDING`):**
   - `req.tid` is **still registered** in `peer.pending_requests`. The reply matches `req` normally (whether elicited by Attempt 1 or Attempt 2), sets `peer.reply_time = now`, `peer.expired = false`, removes `req.tid`, marks `req.state = COMPLETED`, clears `sn.candidate = false`, and stores `token`. When the already-scheduled `retry_timer` later fires, it sees `req.state != PENDING` and does nothing (`src/network_engine.cpp:349`).
2. **Duplicate `Reply` After Request Already Completed:**
   - The first `Reply` already removed `tid` from `peer.pending_requests`. The duplicate finds neither a pending request nor an open subscription channel (nor an anonymous request), entering the unmatched branch (`src/network_engine.cpp:656-662`): it updates `peer.time = now` and `peer.expired = false` (leaving `peer.reply_time` unchanged), offers non-client `peer` to the routing table (`confirm = 1`), and **silently drops the duplicate payload**.
3. **Very Late `Reply` Arriving After Hard Timeout (Peer Already Marked `expired`):**
   - When hard timeout fired, `peer.expired` became `true`, `req.state` became `EXPIRED`, and `peer.pending_requests` was cleared. When the delayed `Reply` finally arrives:
     - If **unfragmented**, it enters the unmatched branch (`src/network_engine.cpp:656-662`): **`peer.expired` is cleared to `false`**, `peer.time = now` (reviving the peer to `dubious`, or `good` if an earlier `reply_time` within 120 minutes exists), and non-client `peer` is offered to its routing bucket and active searches (`confirm = 1`), while **discarding the stale reply's `token`, `values`, and `nodes`**.
     - If **fragmented** (`value_parts` non-empty), the expected-reply pre-check sees `peer.pending_requests[tid]` absent and drops all fragments at ingress, leaving `peer.expired == true` (`src/network_engine.cpp:56-62`, `586`).
4. **Unsolicited `Reply` or `Error` with Unknown `tid`:**
   - Identical to Case 3: unfragmented packets update `peer.time = now` (`confirm = 1`) and drop the payload; fragmented `Reply` packets are dropped at ingress with zero state change (`tests/test_networkengine.cpp:314-329`).

---

## 5. Bootstrap

### 5.1 Initial State and Sources of Seed Knowledge

At cold start (`src/dht.cpp:1993-2055`), a node initializes:

- `myid` (configured or uniformly random non-zero 160-bit ID; overwritten if a configured `persist_path` file contains a non-zero `id`, `src/dht.cpp:2926-2946`);
- one empty root bucket `[0x00...00, 2^160)` for each bound socket family (`IPv4`, `IPv6`);
- two random token secrets (`secret`, `oldsecret`);
- `status = Disconnected` on each bound family;
- three background timers: `confirmNodes` in `U[3 s, 5 s]`, `expire` in `U[2 min, 6 min]`, and `rotateSecrets` in `U[15 min, 45 min]`.

A fresh node has no built-in hardcoded bootstrap servers in the protocol engine. Initial peer knowledge must come from at least one of three external inputs:

1. **Bootstrap Endpoints (`addBootstrap(host, service)`):** Domain names or IP literals plus port strings (defaulting port `0` / empty service to UDP port **`4222`**, `DHT_DEFAULT_PORT`; `include/opendht/network_utils.h:35`, `src/dht.cpp:2288-2289`). Here the node knows only candidate socket addresses—**not** peer Node IDs.
2. **Pre-Known Contacts (`insertNode(id, addr)` or `loadState`):** Previously exported `(Node ID, SockAddr)` pairs inserted with `confirm = 0` (`src/dht.cpp:2520-2526`, `2935-2936`). Because `time` and `reply_time` remain `min_time`, these contacts are initially **dubious** (`!isGood(now)`), placing the family in `Connecting` rather than `Connected` (`src/dht.cpp:56-62`).
3. **Unsolicited Inbound Traffic:** Any valid request (e.g., `Ping`, `FindNode`) arriving on the node's bound UDP port from another peer on the same `network`.

### 5.2 First Messages Sent

- **Path A — Configured Bootstrap Endpoints (`src/dht.cpp:2272-2316`, `2529-2550`):**
  Adding a bootstrap endpoint sets `bootstrap_pending = true` and schedules `bootstrap()` at `now`. When `bootstrap()` executes (provided **both** IPv4 and IPv6 are currently `Disconnected`), it resolves every `(host, service)` entry into IPv4/IPv6 socket addresses and sends a **`Ping` request** to each resolved address using a placeholder target `Node(id = 0, addr = sa)` tracked in `anonymous_requests[tid]`, incrementing `pending_pings` (`status` becomes `Connecting`). `bootstrap()` also schedules its next retry at `now + bootstrap_period` (starting at `10 s` and doubling on each cycle).
- **Path B — Pre-Loaded `(id, addr)` Contacts Only (`src/dht.cpp:252-255`, `2097-2156`, `2326-2355`):**
  `insertNode` sends no immediate packet, but inserting into an initially empty routing table schedules `confirmNodes()` in **`1 s`** (`src/dht.cpp:252-255`). When `confirmNodes()` fires, `bucketMaintenance` sees the root bucket has `time < now - 10 min`, picks a random 160-bit target ID, and sends a **`FindNode`** request directly to a randomly chosen pre-loaded contact in that bucket (`want = WANT4 | WANT6` if dual-stack and the other family's bucket has `< 8` nodes).

### 5.3 How Replies Change Knowledge and Drive Self-Discovery

Tracing Path A from the first bootstrap `Reply` (`Pong`):

1. **Peer Identification & Bucket Insertion:** When a bootstrap server at `from` returns `Reply(tid, id = B_id, sa)`, transaction matching binds `anonymous_requests[tid]` to peer `(B_id, from)` in the peer table, sets `time = now` and `reply_time = now` (`B` is now **good**!), records `sa` as a reflexive address vote, inserts `B` into the family's root bucket (`B_bucket.time = now`, `grow_time = now`), and decrements `pending_pings` (`src/network_engine.cpp:651-670`, `src/dht.cpp:243-256`, `2537-2548`).
2. **Transition to `Connected` (`src/dht.cpp:32-48`, `2242-2262`):** Because a bucket now holds at least one `is_good(now)` peer, status evaluation transitions the family to `Connected`:
   - Cancels `bootstrap_timer`, clears `bootstrap_pending = false`, and resets `bootstrap_period = 10 s`;
   - Schedules `step_timer = now` on any already-created searches waiting for contacts.
3. **Self-Lookup (`search(myid)`) and Table Growth (`src/dht.cpp:2059-2157`, `2326-2363`):**
   - When the routing confirmation timer fires (initially at `t_0 + 3..5 s`), if `searches[af]` is empty and `af` is `Connected`, the node launches an internal lookup **`search(myid, af)`** (`src/dht.cpp:2333-2336`).
   - `search(myid, af)` seeds `sr.nodes` with `[B]` from the peer table and sends `FindNode(target = myid)` to `B`.
   - `B` replies with a `token` and up to 8 contacts closer to `myid`. Each referral is added to the peer table (`confirm = 0`), offered to the routing table (splitting the bucket containing `myid` whenever 8 nodes accumulate), and inserted into `sr.nodes`, which iteratively sends `FindNode(target = myid)` (up to 4 in flight) until the 8 closest live peers to `myid` have replied.
   - Because `grow_time >= now - 150 s`, routing confirmation reschedules itself every `U[5 s, 25 s]` (`src/dht.cpp:2357-2361`), alternating between **bucket maintenance** (refreshing any newly split bucket whose `time < now - 10 min` by querying a random ID in that bucket's range) and **neighborhood maintenance** (sending `FindNode` for `myid` with its last byte randomized, requesting `WANT4 | WANT6` if dual-stack so a single-family bootstrap automatically populates the second family's routing table; `src/dht.cpp:2063-2093`). Once no bucket needs refreshing and `150 s` have elapsed since the last `myid`-bucket growth, routing confirmation settles into its steady-state `U[60 s, 180 s]` cadence.

### 5.4 First Ordinary Lookup and Absence of a "Bootstrap Complete" State

**There is no distinct "bootstrap complete" state in the protocol.** `Connected` simply means at least one `is_good(now)` routing contact exists in at least one bucket of that address family (`src/dht.cpp:54-55`).

**Observable condition permitting useful work:** As soon as the peer table contains **even one** non-expired, non-client routing contact (for instance, the instant the very first bootstrap `Pong` arrives—even *before* the self-lookup `search(myid)` has started), an ordinary `get(K)`, `put(K, V)`, or `listen(K)` can proceed:

1. Creating `search(K, af)` refills `sr.nodes` with `[B]` from the peer table.
2. The first search step sends `GetValues(h = K, SELECT id)` (for `get`) or `FindNode(target = K)` (for `put`/`listen` pre-sync) to `B`.
3. `B`'s reply supplies referrals closer to `K` (populating both `sr.nodes` and the routing table along the path to `K`), iteratively converging on the 8 closest live peers to `K` without waiting for `search(myid)` to finish.

### 5.5 Behavior with No Initial Contacts or No Replies

- **No Initial Contacts Configured:** Both routing tables stay empty (`Disconnected`), bootstrap has nothing to ping, and routing confirmation is a no-op. If the local caller invokes a one-shot `get`, `query`, or `put` directly on the core state machine while the peer table has zero contacts, `sr.nodes` remains empty and the first search step immediately expires the search (`0 >= min(0, 25)` at `src/dht.cpp:831`), failing the operation (`done = false`). Conversely, a `listen` or `permanent` `put` survives search expiration (`done` remains `false`, `expired = true`; `src/search.h:783-818`); if any valid peer later contacts this node or seed contacts arrive, that peer is inserted into the dormant search, clearing `sr.expired = false` and resuming the operation (`src/dht.cpp:178-208`, `src/search.h:927`).
- **Bootstrap Contacts Configured, Zero Replies:** Each bootstrap round pings every resolved bootstrap address (if DNS resolution itself fails, no pings are sent for that hostname in that round, `pending_pings` stays `0`, and backoff still advances). Each unanswered `Ping` retransmits at `~1 s`, `~3 s`, `~7 s` and expires around `~7–9.75 s`, returning `pending_pings` to `0` (`Connecting` $\to$ `Disconnected`). Meanwhile `bootstrap_timer` retries all bootstrap hostnames at exponentially increasing intervals: `10 s`, `20 s`, `40 s`, `80 s`, $\dots$, capped at **`24 hours`** (`src/dht.cpp:28`, `2299-2305`), indefinitely until at least one family leaves `Disconnected`. *(Subtle dual-stack detail at `src/dht.cpp:2244`, `2273`: as soon as **either** IPv4 or IPv6 reaches `Connected`, `bootstrap_timer` is cancelled for the entire node; the still-`Disconnected` second family thereafter relies on cross-family `WANT4 | WANT6` referrals or unsolicited inbound traffic unless `Disconnected` recurs on both families.)*

---

## 6. Time and Progress

### 6.1 Elapsed Monotonic Time versus Shared Timestamps

Time is an explicit input to every transition (`scheduler.time()`; `src/dht.cpp:2214-2226`). The protocol separates two notions of time:

1. **Local Elapsed Time (Monotonic Clock):** All request timeouts, retry backoffs, multi-part reassembly windows, peer freshness (`10 min` / `120 min`), token rotation (`15–45 min`), search sync validity (`10 min`), listener refresh/expiry, storage lease countdowns, and housekeeping sweeps are computed exclusively against the node's local monotonic clock. No monotonic clock value is ever serialized onto the wire.
2. **Shared Creation Timestamp (`created`, Wall Clock):** Only `AnnounceValue` (for one-shot announcements where `created < local_now`) and `UpdateValue` (for value pushes where `created < local_now`) transmit an integer wall-clock timestamp `created` (`src/network_engine.cpp:1422`, `1515`). Recipients clamp `created = min(msg.created, local_now)` (`src/dht.cpp:1433`, `2787`). All lease refreshes (`Refresh` and `UpdateValue` `re`) carry **no** timestamp; recipients simply advance expiration relative to their own `local_now`.

---

### 6.2 Complete Inventory of Timers, Retries, Refreshes, and Expirations

| Timer / Deadline | Owner | Event That Starts or Resets It | What Cancels It | What Happens When It Fires / Elapses |
| :--- | :--- | :--- | :--- | :--- |
| **Request Retry Timer (`retry_timer`)** (`src/request.h:39`, `119`, `src/network_engine.cpp:347-385`) | Outgoing `Request` | Started on `sendRequest` (`d_1 = 1.0..1.25 s`); reset on each retransmission (`d_{k} = 2 d_{k-1} + U[0, 250 ms]`, `k = 2, 3`). | Request transitions out of `PENDING` (`Reply`, handled `Error`, `cancelRequest`, or `node.setExpired()`). | At `attempt_count == 1`: calls `on_expired(req, false)` (`sn.candidate = true`) and sends Attempt 2. At `attempt_count == 2`: sends Attempt 3. When `attempt_count >= 3` and `now > last_try + d`: calls `node.setExpired()`, failing all pending requests and closing all sockets on that peer. |
| **Socket Neighbor Confirmation Hint (`UDP_REPLY_TIME = 15 s`)** (`include/opendht/network_engine.h:406`, `src/network_engine.cpp:361`) | Per-peer `reply_time` | Updated whenever a matched `Reply` or `Error` arrives from `peer`. | Never cancelled; ages out after `15 s`. | Outbound UDP sends pass `MSG_CONFIRM` (`confirmed = true`) iff `reply_time >= now - 15 s`. |
| **Multi-Part Idle Timeout (`RX_TIMEOUT = 3 s`)** (`include/opendht/network_engine.h:392`, `src/network_engine.cpp:546-557`, `619`, `1701`) | `(from, tid)` reassembly entry | Started on first header or early `ValueData`; reset whenever a valid non-overlapping fragment or header is appended. | Reassembly completes (`complete() == true`) and erases entry. | If `now - last_part >= 3 s`, discards the incomplete message and all buffered fragments silently. |
| **Multi-Part Total Cap (`RX_MAX_PACKET_TIME = 10 s`)** (`include/opendht/network_engine.h:393`, `src/network_engine.cpp:523`, `608`, `1705`) | `(from, tid)` reassembly entry | Started once when the `(from, tid)` reassembly entry is first created. | Reassembly completes and erases entry. | If `now - start >= 10 s`, discards the incomplete reassembly entry even if fragments are still trickling in. |
| **Peer Activity & Good Windows (`10 min` / `120 min`)** (`include/opendht/node.h:36-38`, `src/node.cpp:36-40`) | Per-peer `Node` | `time` set on any received packet from peer (or first search insertion); `reply_time` set on any matched `Reply`/`Error`. | `node.setExpired()` immediately forces `!isGood`; `connectivityChanged` resets bucket node `time` to `min`. | Once `now > time + 10 min` (`isOld`) or `now > reply_time + 120 min`, `isGood(now)` becomes `false`: peer is excluded from `findClosestNodes` referrals and treated as `dubious` on bucket overflow; unconfirmed referrals may overwrite `addr` once `isOld`. |
| **SearchNode Sync Timer (`syncJob`, `10 min`)** (`src/dht.cpp:315-318`, `src/search.h:139`) | `SearchNode` | Set to `last_get_reply + 10 min` on each valid `FindNode` / `GetValues` `Reply`. *(Not advanced by `Listen` replies or `UpdateValue` token refreshes; `src/search.h:165-171`.)* | Replaced on next `FindNode` / `GetValues` `Reply`; cancelled on `SearchNode` destruction / `sr.expire()`. | `sn.isSynced(now)` becomes `false`; triggers `searchStep(sr)` to send a fresh `FindNode`/`GetValues` to re-verify topology and refresh `last_get_reply`. |
| **Search Refill Cooldown (`10 min`)** (`src/dht.cpp:808-810`, `837`) | Per-key search | `refill_time = now` whenever the search refills peers from the peer table. | Search destruction. | Allows search step to re-seed `sr.nodes` from the peer table when `< 14` non-bad nodes are present and `|sr.nodes| < 25`. |
| **Permanent Announce Refresh (`type.expiration - 10 s`)** (`include/opendht/dht.h:366`, `src/dht.cpp:519-521`, `538-540`) | `(sn, vid)` `acked` entry | Set to `(now + type.expiration) - 10 s` upon `Reply` to permanent `AnnounceValue` or `Refresh`. | `CancelPut(h, vid)`, replacement edit of `vid`, or search expiry. | Triggers search step, issuing `SELECT id, seq WHERE id = vid` probe followed by `Refresh` (or `AnnounceValue` if missing/`seq` stale/`404`). |
| **Client Listen Refresh (`20 s` default; `290 s` if `public_stable`)** (`include/opendht/dht.h:363-366`, `src/dht.cpp:704-709`, `src/search.h:413-418`) | `(sn, Query)` `listen_state` | Set to `reply_time + (public_stable ? 5 min : 30 s) - 10 s` upon `Reply` to `Listen`. (Reset to `now` on `ConnectivityChanged`.) | `Error 401`, peer expiry, peer pushed past top 4 listen nodes, or shared subscription cache expiry after `CancelListen`. | Triggers search step; since `reply_time + listen_expire <= now + 1 s`, re-sends `Listen` with the **same `sid`** and latest `sn.token`. |
| **Server Remote Listener Expiry (`10 min`)** (`src/storage.h:313-321`, `src/listener.h:36-54`) | `store[h].remote_listeners[peer, sid]` | `listener.time = now` on initial `Listen` or refreshing `Listen` for `(peer, sid)`. | Erased when `peer` has no remaining listeners or `store[h]` is cleared. | Evaluated during housekeeping (`every 2–6 min` or on remote quota overflow): if `listener.time + 10 min < now`, erases `(peer, sid)` without notifying the subscriber. |
| **Per-Peer Subscription Cache Lease + Synced Grace (`1x` vs `2x type.expiration`)** (`src/value_cache.h:61-80`, `src/dht.cpp:685-692`) | `(sn, Query)` per-peer value cache | Each cached value gets `expiration = now + type.expiration` on add or refresh. | Explicit `expired_values` notification for `vid`, cache clear, or eviction past `4096` values (oldest `created` evicted first; `src/value_cache.h:81-94`). | Effective deadline is `expiration + type.expiration` while `status == SYNCED`, dropping immediately to `expiration` when `UNSYNCED` (`tests/test_valuecache.cpp:462-542`). When `<= now`, removes value and decrements shared `ref_count`. |
| **Shared Subscription Cache Retention (`60 s`)** (`src/op_cache.h:154-158`, `src/search.h:624-642`) | Shared subscription cache | `last_removed = now` when the last local subscriber for that query calls `CancelListen`. | A new local subscriber attaches to the same query within `60 s`. | Once `last_removed + 60 s < now`, destroys the shared cache, removes the query from `sr.listeners`, and closes remote `sid` channels. |
| **Local Storage Value Lease (`expiration_timer`)** (`src/dht.cpp:1433-1476`, `1523-1573`, `2883-2889`) | Stored value in `store[h]` | Scheduled at `created + type.expiration` on non-permanent store, or `max(old_exp, now + type.expiration)` on refresh. (Local permanent puts have no expiration.) | `CancelPut`, overwrite edit, quota eviction, or handoff clear. | Sweeps values with `expiration < now` *(note strict `<` in `src/storage.h:324`; if triggered at exact `expiration == now`, swept on next housekeeping pass)* and pushes `expired_values` IDs to all remote and local subscribers. |
| **Storage Persistence / Handoff (`10 min`)** (`include/opendht/dht.h:357`, `src/dht.cpp:1447`, `2160-2212`) | `store[h].maintenance_time` | Scheduled at `now + 10 min` when `store[h]` is created (if `maintain_storage == true`); rescheduled `+ 10 min` each run while `store[h]` survives. | `store[h]` erased. | For each running family with $\ge 8$ good nodes where the 8th closest good node is closer to `h` than `myid`, re-announces every value whose `expiration > now + 10 min` to that closer cluster; if **neither** running family keeps `myid` within the top 8 closest nodes, **clears all values in `store[h]` locally** (`src/dht.cpp:2195-2207`). |
| **Bootstrap Retry (`10 s` $\to$ `24 h` exponential)** (`src/dht.cpp:28`, `2272-2319`) | Node `bootstrap_timer` | Scheduled at `now` on `addBootstrap` / `Disconnected`; rescheduled at `now + bootstrap_period` (`period = min(period * 2, 24 h)`). | Either family leaving `Disconnected` or clearing bootstrap endpoints. | Re-resolves bootstrap hostnames and sends `Ping` to every resolved address while both families are `Disconnected`. |
| **Routing Confirmation (`confirm_nodes_timer`)** (`src/dht.cpp:2043`, `2059-2157`, `2326-2363`) | Node | Initial `U[3 s, 5 s]`; `now + 1 s` on cold-table peer arrival or bucket-maintenance timeout; `now` on `ConnectivityChanged`; else `U[5 s, 25 s]` if maintenance work fired, `U[60 s, 180 s]` if idle. | Node destruction. | Starts `search(myid)` if `Connected` with empty `searches`; runs bucket maintenance (when `B.time < now - 10 min` or `B.nodes` empty) else neighborhood maintenance (if `grow_time >= now - 150 s`). |
| **Periodic Housekeeping (`expire_timer`, `U[2 min, 6 min]`)** (`include/opendht/dht.h:360`, `src/dht.cpp:260-294`, `2229-2239`) | Node | Started at cold start; self-reschedules every `U[2 min, 6 min]`. | Node destruction. | Purges `expired` nodes from buckets (pinging `B.cached` when an entry is purged), sweeps expired stored values/listeners and remote storage quotas, and erases idle searches (`gets`, `announces`, `listeners` all empty and `step_time < now - 62 min`). |
| **Token Secret Rotation (`U[15 min, 45 min]`)** (`src/dht.cpp:1649-1657`, `2047`) | Node | Run at startup; self-reschedules every `U[15 min, 45 min]`. | Node destruction. | Rotates previous secret $\leftarrow$ current secret and draws a fresh random current secret, invalidating tokens from two generations ago. |
| **Inbound Rate-Limiter Window (`1 s`)** (`include/opendht/rate_limiter.h:20-58`, `src/network_engine.cpp:407-426`) | Node & per-endpoint | Each non-`Reply`, non-`Error` packet records `now` if `< quota` timestamps exist after `now - 1 s`. | Inactive per-endpoint limiters garbage-collected every `max_peer_req_per_sec` checks. | Drops excess inbound requests/fragments once quota within `[now - 1 s, now]` is full. |

---

### 6.3 Protocol-Coupled Timing Constraints versus Local Policy

Not every constant in Section 6.2 must match between two implementations. Interoperability depends on **four cross-peer timing inequalities**, whereas remaining durations are local responsiveness/resource trade-offs:

1. **Subscriber Refresh $<$ Server Listener Timeout (Protocol-Coupled):**
   A subscribed peer **MUST** refresh its `Listen` registration strictly before the storage node purges idle listeners (`10 minutes` in OpenDHT), with margin for packet loss and retries. OpenDHT's defaults (`20 s` NAT-safe, `290 s` `public_stable`) leave ample headroom under `10 min`. Conversely, a storage-node implementation **MUST NOT** expire active listeners faster than `5 minutes` or `public_stable` OpenDHT subscribers will silently lose subscriptions between refreshes.
2. **Permanent Value Refresh $<$ Value-Type Storage Expiration (Protocol-Coupled):**
   A permanent publisher **MUST** refresh or re-announce before the storage node's `type.expiration` elapses (`type.expiration - 10 s` in OpenDHT), and storage nodes and subscribers sharing a 16-bit value `type` need consistent `expiration` durations so server-side expiry and subscriber per-peer cache grace periods (`2 * type.expiration` while synced) agree. *(Note: if an application defines a custom type with `expiration <= 10 s`, OpenDHT's `refresh_time - 10 s` schedules re-probing immediately upon every confirmation.)*
3. **Client Token Cache Window $\le$ Server Token Validity Window (Protocol-Coupled):**
   OpenDHT treats a search peer's token as usable for `10 minutes` before re-querying (`src/search.h:139`), while `Listen` pushes can extend token usage even longer. Because OpenDHT's dual-secret rotation (`U[15 min, 45 min]`) guarantees every issued token remains valid for at least `15 minutes` (assuming stable client `(IP, port)`), cached tokens rarely expire mid-sync. A peer rotating token secrets faster than `10 minutes` will trigger `Error 401` cycles (and hit the unhandled `Refresh` `401` issue flagged in Section 3.2.9).
4. **Fragment Sender Pacing $<$ Receiver Reassembly Windows (Protocol-Coupled):**
   Any sender emitting multi-part `ValueData` messages to an OpenDHT peer **MUST** keep consecutive fragment gaps well below `3 s` (`RX_TIMEOUT`) and complete the entire message within `10 s` (`RX_MAX_PACKET_TIME`; `src/network_engine.cpp:1701-1710`; OpenDHT transmits all fragments back-to-back immediately after the header, `src/network_engine.cpp:1139-1176`).
5. **Purely Local Policy / Implementation Tuning:**
   Request retry count (`3`) and jittered base (`500 ms`), parallel search width (`4`), search list buffer (`14`), bucket maintenance intervals (`5–25 s` / `60–180 s`), idle search retention (`62 min`), post-cancel subscription cache retention (`60 s`), housekeeping period (`2–6 min`), and memory/rate-limit caps can be tuned locally without breaking peer interoperation, provided `TARGET_NODES = 8` is respected for closest-node referral counts and announce convergence width.

---

### 6.4 Worked Timeline: Replies Arriving After Timeouts

Suppose Node $A$ (`myid = 0x10...`) is executing `get(K)` and has two peers in its IPv4 search frontier `sr.nodes`: Peer $P_1$ (closer to $K$) and Peer $P_2$ (farther from $K$), with concurrency limit `1` illustrated for clarity (in OpenDHT up to `4` run in parallel, so $P_5$ plays the role of $P_2$ when 4 peers are already in flight). Assume jitter draws `100 ms` on each step.

#### Scenario 1 — Reply Arrives After Soft Timeout (While Retry Is Still Pending)

- **`t = 0.000 s` (Initial transmission):**
  - $A$ allocates `tid = 41` on $P_1$, sends `GetValues(tid = 41, h = K, SELECT id)` (Attempt 1), stores `P1.pending_requests[41] = req`, sets `req.attempt_count = 1`, `req.last_try = 0.000 s`, `req.attempt_duration = 1.100 s`, and schedules `retry_timer` at `t = 1.100 s`.
  - Packet 1 is delayed in the network (not lost), arriving at $P_1$ late.
- **`t = 1.100 s` (Soft timeout fires):**
  - `retry_timer` fires while `req.state == PENDING` and `req.attempt_count == 1`.
  - **Retained state:** `req` remains `PENDING` and **stays in `P1.pending_requests[41]`**; `P1.expired` remains `false`.
  - **Soft-expiry action:** `on_expired(req, over = false)` sets **`sn(P1).candidate = true`**. Because `P1` is now classified as "bad" (`candidate == true`) for concurrency accounting (`src/dht.cpp:404`), `searchStep` immediately starts querying the next peer **$P_2$** in parallel without waiting further on $P_1$!
  - **Retransmission:** $A$ sends Attempt 2 of `tid = 41` to $P_1$, sets `req.attempt_count = 2`, `req.last_try = 1.100 s`, `req.attempt_duration = 2.300 s`, and schedules `retry_timer` at `t = 3.400 s`.
- **`t = 1.450 s` (Delayed `Reply` to Attempt 1 arrives from $P_1$):**
  - **State still present:** `P1.pending_requests[41]` still points to `req` (`state == PENDING`).
  - **Next actions:** $A$ matches `tid = 41` to `req`, sets `P1.time = 1.450 s`, `P1.reply_time = 1.450 s`, erases `41` from `P1.pending_requests`, marks `req.state = COMPLETED`, updates $P_1$'s bucket (`confirm = 2`), sets **`sn(P1).candidate = false`**, stores $P_1$'s `token` and `last_get_reply = 1.450 s`, schedules `sn(P1).syncJob` at `t = 601.450 s`, and issues per-`vid` pagination `GetValues` requests for any returned IDs.
- **`t = 1.600 s` (Duplicate `Reply` to Attempt 2 arrives from $P_1$):**
  - `P1.pending_requests[41]` was already erased at `t = 1.450 s`. $A$ updates `P1.time = 1.600 s`, offers $P_1$ to its bucket with `confirm = 1`, and **discards the duplicate payload**.
- **`t = 3.400 s` (Scheduled `retry_timer` wakes up):**
  - `requestStep` sees `req.state == COMPLETED` (`!req.pending()`) and does nothing.

#### Scenario 2 — Very Late Reply Arrives After Hard Timeout

Suppose instead $P_1$'s replies are stalled behind a severe routing outage for 9 seconds:

- **`t = 0.000 s`:** Attempt 1 sent (`tid = 41`, `d_1 = 1.100 s`, timer `1.100 s`).
- **`t = 1.100 s`:** Soft timeout (`sn(P1).candidate = true`); Attempt 2 sent (`d_2 = 2.300 s`, timer `3.400 s`).
- **`t = 3.400 s`:** Attempt 3 sent (`attempt_count = 3`, `last_try = 3.400 s`, `d_3 = 4.700 s`, timer `8.100 s`).
- **`t = 8.105 s` (Hard timeout fires; `8.105 > 3.400 + 4.700`):**
  - Final expiration holds (`8.105 > 8.100`). $A$ marks peer $P_1$ expired:
    - `P1.expired = true` (`P1` remains in the peer table and in its routing bucket slot until displaced or swept by housekeeping, and `sn(P1)` remains in `sr.nodes` as bad);
    - `req.state = EXPIRED`, `P1.pending_requests` is **cleared**, any `P1.open_sockets` are **closed**, and `sn(P1).get_requests` erases `req`, scheduling `sr.step_timer = 8.105 s`.
- **`t = 9.000 s` (Stalled unfragmented `Reply(tid = 41)` finally arrives from $P_1$):**
  - **State still present:** `P1` still exists in the peer table (with `expired == true`), in its routing bucket (if not yet replaced), and in `sr.nodes`; however, **`P1.pending_requests[41]` is gone** and `req.state == EXPIRED`.
  - **Next actions (`src/network_engine.cpp:656-662`, `src/dht.cpp:243-256`):**
    1. Peer lookup finds `P1` in the peer table and confirms `P1.addr`.
    2. Transaction lookup finds neither `P1.pending_requests[41]` nor `P1.open_sockets[41]`.
    3. Unmatched-packet handling sets `P1.time = 9.000 s` and **clears `P1.expired = false`** (leaving `P1.reply_time` unchanged, so `P1` becomes `dubious` unless an earlier reply within the last 120 minutes existed).
    4. Routing-table update (`confirm = 1`) keeps/reinserts `P1` in its bucket and offers `P1` to active searches: if `sr` is still active and has `< 14` non-bad entries, `P1` is refreshed in `sr.nodes` and `sr.step_timer` is scheduled at `9.000 s`, allowing the next search step to issue a **new request with a fresh `tid`** to $P_1$ if needed.
    5. The stale `tid = 41` reply payload (`token`, `values`, `nodes4`) is **discarded**. (Had `Reply(tid = 41)` been a multi-part message with `value_parts`, the expected-reply pre-check at `src/network_engine.cpp:586` would have dropped it before Step 1, leaving `P1.expired == true`.)
