# unauthorized-mutation-rejected — Forged Tokens, Unauthorized Edits, and Spoofed Owners Never Mutate Storage

- **Priority:** High
- **Type:** Safety
- **Primary Assertion:** `Always` (`"unauthorized_write_or_edit_never_mutates_storage"`)
- **Surfaced by Focuses:** Focus 6 (Security Boundaries)

## Evidence Trail & Relevant Code Paths

OpenDHT enforces three layered write-authorization boundaries on untrusted UDP peers:
1. **Per-`(SockAddr, secret)` Write Tokens (`src/dht.cpp:1605-1636, 2766-2771, 2777-2785, 2847-2852`)**:
   `onListen`, `onAnnounce`, and `onRefresh` call `verifyToken(node->getAddr(), token)`, checking `token.size() == TOKEN_SIZE (32)` against `makeToken(addr, false)` (current `secret`) and `makeToken(addr, true)` (`old_secret`). Mismatches throw `DhtProtocolException(UNAUTHORIZED, "Incorrect token")`.
2. **Signed Value Ownership & Signature Verification (`src/securedht.cpp:179-243`)**:
   - `SecureDht::storePolicy` (`lines 184-209`): if `v->isSigned()`, calls `v->checkSignature()` (verifying GnuTLS RSA/ECDSA signature over packed `{seq, owner, recipient, type, data, user_type}`, `src/value.cpp:265-305`).
   - `SecureDht::editPolicy` (`lines 211-241`):
     - If existing value `o` is **signed**, `editPolicy` rejects any replacement `n` if `!n->isSigned()`, `!o->owner || !n->owner`, `o->owner->getId() != n->owner->getId()`, `n->seq <= o->seq`, or `!n->checkSignature()`.
     - Note: if existing value `o` is **unsigned**, `SecureDht::editPolicy` delegates to the underlying `ValueType::editPolicy` (`default_types.h:55`: `USER_DATA.editPolicy` returns **`false`** always — unsigned `USER_DATA` values with an existing `Value::Id` are immutable once stored!).
3. **`CERTIFICATE_TYPE` Content-Addressing Policy (`include/opendht/default_types.h:76-94`)**:
   `CERTIFICATE_TYPE` (`id = 8`) only permits storing a X.509 certificate blob at key `h` if `cert.getPacked()` parses cleanly and `InfoHash::get(cert.getId()) == h || InfoHash::get(cert.getLongId()) == h`.

## Failure Scenario

1. An adversarial or buggy workload client attempts:
   - Sending `AnnounceValue` / `Refresh` with a token obtained from a *different* source port/IP or corrupted byte,
   - Overwriting Identity `A`'s signed value `(h, vid)` using Identity `B`'s valid signature with higher `seq`,
   - Mutating a byte of `Value::data` or `Value::user_type` after `Value::sign`,
   - Overwriting an existing unsigned `USER_DATA` `(h, vid)` with different `data`, or
   - Storing Identity `B`'s `CERTIFICATE_TYPE` under Identity `A`'s `InfoHash`.
2. Under concurrent valid traffic, retries, and proxy forwarding, any bypass mutates stored values on honest nodes.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** as an Antithesis assertion (`tests/test_crypto.cpp` checks basic sign/verify in isolation without mixed multi-identity DHT traffic or proxy paths).
- **Workload-side instrumentation**:
  Include a negative-test actor in the workload that periodically attempts cross-identity signed edits (`Identity B` attempting `put` on `(h, vid)` created by `Identity A` with `seq + 10`), tampered-signature puts, unsigned `USER_DATA` same-`vid` overwrites, and mismatched-hash `CERTIFICATE_TYPE` puts; assert on every honest `get` and `listen` across the cluster: `Always(observed_value_matches_authorized_writer_state, "unauthorized_write_or_edit_never_mutates_storage")`.

## Key Observations

- Notice `SecureDht::editPolicy` (`src/securedht.cpp:222`) compares **20-byte `InfoHash` `owner->getId()`** (`SHA-1`), not 32-byte `PkId` (`owner->getLongId()`, `SHA-256`). For defensive reliability testing, distinct generated RSA/EC identities have distinct `getId()` values.

## Open Questions

- None

### Investigation Log

#### Can an unsigned `USER_DATA` value ever overwrite an existing `(h, vid)` via `put`?

- **Examined:** `include/opendht/default_types.h:52-58`, `src/dht.cpp:2803-2828` (`onAnnounce`), `src/dht.cpp:1098-1120` (`Dht::put`).
- **Found:** `ValueType::USER_DATA` uses default `editPolicy` (`return false;`, `include/opendht/value.h:76`). On remote nodes, `onAnnounce` (`src/dht.cpp:2808-2818`) checks `if (* vc.data == *v) storageRefresh(...) else if (type.editPolicy(...)) storageStore(...)`, so different unsigned data with the same `vid` is rejected remotely! **Wait — look at local `Dht::put` (`src/dht.cpp:1116`)**: `Dht::put` calls `storageStore(id, v, created)` **directly without checking `storePolicy` or `editPolicy`**! Thus a node calling `runner.put(h, v_modified_same_id)` **DOES overwrite its own local `Storage` entry** while every remote node rejects the edit via `editPolicy` — creating silent local-vs-remote divergence if an application reuses `Value::Id` on unsigned `put`!
- **Conclusion:** Critical subtlety documented! Local `Dht::put` bypasses `storePolicy`/`editPolicy` (`src/dht.cpp:1116`), whereas remote `onAnnounce` enforces both. Workload tests should keep unauthorized attempts on a dedicated negative-actor node and assert honest nodes never accept them!
