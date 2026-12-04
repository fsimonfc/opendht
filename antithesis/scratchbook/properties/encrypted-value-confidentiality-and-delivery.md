# encrypted-value-confidentiality-and-delivery — `putEncrypted` Delivers Decrypted Plaintext Exclusively to Intended Recipient Across Cold Certificate Discovery

- **Priority:** High
- **Type:** Safety
- **Primary Assertion:** `AlwaysOrUnreachable` (`"encrypted_put_decrypted_only_by_intended_recipient"`)
- **Surfaced by Focuses:** Focus 6 (Security Boundaries), Focus 7 (Distributed Coordination)

## Evidence Trail & Relevant Code Paths

`SecureDht::putEncrypted` (`src/securedht.cpp:398-475`) supports two overloads:
1. `putEncrypted(hash, Sp<Value>, const InfoHash& to, DoneCallback cb, bool permanent)` (20-byte `InfoHash` recipient) and `putEncrypted(hash, const PkId& to, ...)` (32-byte `PkId` recipient).
2. **Cold Certificate Lookup Path (`src/securedht.cpp:404-432`)**:
   - Calls `findPublicKey(to, [=](const Sp<crypto::PublicKey>& pk) { ... })` (`src/securedht.cpp:114-165`), which checks local `nodesPubKeys_` / `nodesCertificates_` first and, on a cache miss, issues a DHT `get(InfoHash::get(to))` to fetch `CERTIFICATE_TYPE` (`id = 8`).
   - Remember how certificates get published in the first place (`src/securedht.cpp:40-49`): in `SecureDht::SecureDht`, `dht_->addOnConnected([=]() { put(InfoHash::get(certId), ... permanent=true); put(InfoHash::get(certLongId), ... permanent=true); })`!
   - **Race / Failure Window**:
     - If Recipient `R` just booted or experienced bootstrap packet loss, `R`'s `CERTIFICATE_TYPE` `put` may still be in flight when Sender `S` calls `putEncrypted(..., R.getId(), cb)`.
     - Unlike `permanent = true` values themselves, `findPublicKey` performs a **single one-shot `dht_->get`** (`src/securedht.cpp:130`)! If that `get` misses `R`'s certificate due to transient packet loss or startup race, `putEncrypted` invokes `cb(false, {})` and **never retries**, even when `permanent = true` was passed to `putEncrypted`!
3. **Decryption & Bystander Isolation (`src/securedht.cpp:251-285`, `src/value.cpp:307-360`)**:
   - `Value::encrypt(privkey, to_pubkey)` signs the inner plaintext, serializes it, generates an ephemeral AES-GCM key encrypted to `to_pubkey`, and populates `cypher` (clearing cleartext `data`, `owner`, `signature`).
   - On `get` / `listen`, `SecureDht::getCallbackFilter` checks `v.isEncrypted()`: only a node possessing `key_` can call `v.decrypt(*key_)` without throwing `DecryptError`; any other `SecureDht` node catches `DecryptError` (`src/securedht.cpp:262-267`) and filters the value out of user callbacks (`return {}`), while raw non-`SecureDht` storage nodes see only `v.isEncrypted() == true` (`v.data.empty()` and `!v.cypher.empty()`).

## Failure Scenario

1. Node `S` (Identity `Id_S`) calls `putEncrypted(h, R_pkId, val, cb)` targeting Node `R` (Identity `Id_R`), while Node `B` (Identity `Id_B`, bystander) also runs `get(h)` and `listen(h)`.
2. Under network faults:
   - If `cb(true, nodes)` fires, `R` must be able to decrypt the exact plaintext + verified `owner == Id_S`, while `B`'s `SecureDht` callback **never** receives `val` (neither plaintext nor un-filtered ciphertext) and raw wire/storage inspection never exposes cleartext `data`.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** as an Antithesis assertion (`tests/test_crypto.cpp` tests 2-node localhost encryption after `sleep_for`).
- **Workload-side instrumentation**:
  - Whenever `putEncrypted` completes with `ok == true`:
    1. Assert on every bystander `SecureDht` node (`Id != Id_R`) listening or querying `h` that `val->id` is **never** delivered to the decrypted user callback, and on raw `Value` inspection `v->data.empty() && !v->cypher.empty()`: `AlwaysOrUnreachable(bystander_never_observes_plaintext && recipient_decrypts_exact_payload_and_owner, "encrypted_put_decrypted_only_by_intended_recipient")`.

## Open Questions

- None

### Investigation Log

#### Does `SecureDht::getCallbackFilter` drop undecryptable encrypted values for non-recipients, or pass raw ciphertext through?

- **Examined:** `src/securedht.cpp:251-285` (`getCallbackFilter`), `src/crypto.cpp:193-229` (`PrivateKey::decrypt`), `src/value.cpp:335-360` (`Value::decrypt`).
- **Found:** In `SecureDht::getCallbackFilter` (`src/securedht.cpp:254-269`), if `v.isEncrypted()`:
  - If `!key_` (node has no identity), it returns `{}` (filtered out!).
  - If `v.recipient` is set and `v.recipient != getId()`, it returns `{}` immediately without attempting RSA/EC decryption.
  - Otherwise it calls `v.decrypt(*key_)`; on `DecryptError`, it logs warn/debug and returns `{}`!
  Thus a `SecureDht` bystander must **never** see another recipient's encrypted value in its application callbacks.
- **Conclusion:** Verified in `src/securedht.cpp:254-269`; invariant is exact.
