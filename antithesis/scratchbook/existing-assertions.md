---
sut_path: .
commit: 441e26c897f071b102ad4a57a99a4cf033608251
updated: 2026-12-03
external_references:
  - path: doc/opendht-core-protocol.md
    why: User-authorized supplemental OpenDHT core protocol RFC draft ("The directory and Gemini's own rfc draft") consulted for candidate protocol behaviors, timers, and state-machine edge cases, independently verified against local source and tests.
---

# Existing Assertions Inventory

## Summary

A repository-wide search across the OpenDHT checkout (C++ headers and sources under `include/`, `src/`, `tools/`, `c/`, `python/`, `tests/`, and build files `CMakeLists.txt`, `meson.build`, `docker/*`) found **zero Antithesis SDK integrations or assertions**.

- **Antithesis C++ SDK (`antithesis_sdk.h` / `libantithesis`)**: Not present in `CMakeLists.txt`, `meson.build`, `docker/*`, or any source/header file.
- **Antithesis Python SDK (`antithesis.assertions`, `antithesis.lifecycle`, `antithesis.random`)**: Not present in `python/` or `tools/`.
- **Antithesis assertion macros/functions (`ALWAYS`, `SOMETIMES`, `REACHABLE`, `UNREACHABLE`, `ALWAYS_OR_UNREACHABLE`, `assert_always`, `assert_sometimes`, `assert_reachable`, `assert_unreachable`)**: Zero occurrences.
- **Antithesis lifecycle hooks (`setup_complete`, `send_event`)**: Zero occurrences.
- **Standard C/C++ runtime `assert(...)` macros in production library code (`include/`, `src/`)**: Zero occurrences (`src/crypto.cpp:25` includes `<cassert>`, but invokes no `assert(...)` macro).

> **Unverified Antithesis SDK Note**: `snouty` was not available on `PATH` and external documentation access was disabled for this pass. References in this scratchbook to C++ `antithesis_sdk.h` macros vs. Python `antithesis` SDK calls in a Cython/REST workload harness follow the bundled `antithesis-research` skill references; exact C++ header symbol signatures and link flags for the target Antithesis image should be verified against the tenant's installed SDK during harness implementation.

---

## Existing Non-Antithesis Checks in Production Code (`src/`, `include/`)

Production code relies on exceptions, return-value guards, and warning/error logs rather than invariant assertions:

| Subsystem | File & Lines | Mechanism | What It Checks / Limitations |
| --- | --- | --- | --- |
| DHT initialization | `src/dht.cpp:1767-1769` | `throw DhtException("Opened socket required")` | Rejects `Dht` construction if socket is null or neither IPv4 nor IPv6 is bound. |
| UDP socket binding | `src/network_utils.cpp:231-233` | `throw DhtException("Can't bind socket")` | Throws only if both `s4 == -1` and `s6 == -1`; single-family bind failures are logged and tolerated (`s4` or `s6` left `-1`). |
| Wire protocol validation | `src/dht.cpp:2624-2629, 2720-2733, 2766-2801, 2847-2860` | `throw net::DhtProtocolException` | Rejects missing `info_hash`, invalid `Value::INVALID_ID` (`0`), wrong write token (`401`), or missing refresh key (`404`). Does **not** assert storage acceptance on `AnnounceValue`. |
| MsgPack wire unpacking | `src/parsed_message.h:202-452` | `throw msgpack::type_error` | Rejects malformed top-level maps, non-map `a`/`r`/`u` payloads, empty `Select` sets, and non-array `values`/`want` fields; silently ignores individual malformed `Value` or `FieldValueIndex` elements inside arrays (`parsed_message.h:378-396`). |
| Referral buffer length | `src/network_engine.cpp:1049-1051` | `throw DhtProtocolException::WRONG_NODE_INFO_BUF_LEN` | Verifies `nodes4_raw.size() % 26 == 0` and `nodes6_raw.size() % 38 == 0`; if violated on `Reply`, skips `r.setDone(...)` (`network_engine.cpp:704-709`). |
| Node TID collision fallback | `src/node.cpp:74-83` | Conditional overwrite (`e.first->second->setExpired()`) | Comments `"Should not happen !"` when `requests_.emplace(tid, req)` collides on a 32-bit `Tid`, expiring the older request without asserting. |
| Crypto / AEAD integrity | `src/crypto.cpp:193-229`, `src/securedht.cpp:62-97, 179-243` | `throw DecryptError` / boolean `storePolicy` & `editPolicy` | Rejects bad AES-GCM tags, invalid GnuTLS signatures, mismatched signed `owner` on edit, or non-increasing `seq` on signed value edits. |
| Inbound queue latency guard | `src/dhtrunner.cpp:693-702` | Conditional packet drop + warning log | Drops inbound UDP packets queued longer than `RX_QUEUE_MAX_DELAY` (`650ms`) without asserting or notifying callers. |

---

## Existing CppUnit Test Assertions (`tests/`)

OpenDHT has 16 CppUnit test suites registered in `tests/tests_runner.cpp` (plus `tests/test_c.c` when `OPENDHT_C=ON`). None use Antithesis assertions or deterministic/adversarial network fault injection, but several test single-process or mock-socket slices of candidate properties:

| Test File | Scope Covered | Gaps Relative to Antithesis Properties |
| --- | --- | --- |
| `tests/test_dhtrunner.cpp` | Basic 2-node localhost `put`/`get`, duplicate/override `put`, empty-value quota eviction, `exportValues`/`importValues` quota & `system_clock` format, push-before-run/after-join guards. | Dual-stack localhost only (`run(0)` binds both IPv4 & IPv6); no packet loss/delay/reorder, no multi-hop Kademlia routing (>8 nodes), no single-stack `listen`, no CPU stalls >650 ms. |
| `tests/test_networkengine.cpp` | Mock-socket unit tests for fragmented `ValueData` reassembly (early fragments before header, 57 KB payload, empty/oversize fragments, rate-limit budget). | Single-node synchronous harness with manual `Scheduler`; does not exercise real `UdpSocket`, multi-node retries, `Refresh` 401/404, or `Tid` reuse under loss. |
| `tests/test_valuecache.cpp` | Isolated `ValueCache` add/edit/expire/refresh, `MAX_VALUES=4096` cap, `ListenSyncStatus` state sequence, type-change expiration update. | Isolated class test; no network `UpdateValue` loss, token flush (`401`), or interaction with `OpValueCache`. |
| `tests/test_opcache.cpp` | Isolated `OpValueCache` multi-source refcounting, edit refcount reset to 1, stale `seq` add/expire suppression, same-`seq` conflict suppression. | Does not test partial edit propagation followed by sole-editor disconnect while other peers still hold live `v1` (`refCount` drops to 0 despite live replicas), nor ID-only `onValuesExpired(vids)` without `seq`. |
| `tests/test_storage.cpp` | 2-node remote storage byte quota (`max_store_size`), local byte quota (`max_local_store_size`), independent local vs. remote limits. | Allows `2x` timing margin; does not assert exact `total_store_size` / `total_values` accounting across edits, imports, `maintainStorage` wipes, and `cancelPut`. |
| `tests/test_crypto.cpp` | Key generation, RSA/EC signing, AES-GCM encryption, `SecureDht` signed/encrypted put/get, certificate store. | Small localhost pair without partitions, stale `seq` split-brain during `putSigned` pre-get, or certificate lookup failure during `putEncrypted`. |
| `tests/test_dhtproxy.cpp`, `test_dhtproxy_client.cpp`, `test_dhtproxy_stress.cpp` | REST proxy `get`/`put`/`listen`, push gateway mock (`PushGateway`), subscribe/resubscribe/expire notifications. | Local loopback TCP; does not test proxy crash/restart persistence races, wall-clock jumps on `asio::system_timer`, or `enableProxy(true/false)` transitions under load. |
| `tests/test_pht.cpp` | Prefix Hash Table exact/inexact lookup, z-curve linearization, node split on `MAX_NODE_ENTRY_COUNT`. | Healthy in-process nodes only; does not test concurrent splits, canary loss, or partial DHT write failures leaving orphan PHT internal nodes. |
| `tests/test_threadpool.cpp` | Basic `ThreadPool` task execution and `ExecutionContext` queueing. | Does not test `ExecutionContext::stop()` task cancellation, post-destroy `ongoingTasks` counter leak, or exception safety in `SharedState::run`. |
| `tests/test_parsedmessage.cpp`, `test_infohash.cpp`, `test_value.cpp`, `test_http.cpp`, `test_peerdiscovery.cpp` | Unit tests for MsgPack message fields, `InfoHash` XOR/bit ops, `Value` packing/filters, HTTP client/server requests, multicast discovery. | Component-level happy/error paths without multi-container network faults. |

---

## Cross-Reference Guidance for Property Instrumentation

Because **zero Antithesis assertions currently exist** in the repository:
1. Every proposed property in `property-catalog.md` and `properties/{slug}.md` is **missing** as an Antithesis SDK assertion.
2. Properties can be instrumented in two complementary ways:
   - **Workload / harness side (no C++ rebuild required beyond standard OpenDHT or Python bindings)**: A Python (via `OPENDHT_PYTHON=ON` Cython bindings or HTTP REST calls to `DhtProxyServer`) or C++ test driver links the Antithesis SDK, emits `lifecycle.setup_complete`, drives randomized `get`/`put`/`putSigned`/`putEncrypted`/`listen`/`cancelListen`/`cancelPut`/proxy operations using Antithesis randomness, and asserts externally observable safety, algebraic, and eventual-liveness properties.
   - **SUT C++ side (optional deeper white-box checks)**: Adding a thin header wrapper in `src/` (guarded by a CMake option such as `OPENDHT_ANTITHESIS`) allows white-box `ALWAYS` / `SOMETIMES` / `UNREACHABLE` assertions directly inside `Dht`, `NetworkEngine`, `Storage`, `OpValueCache`, `DhtRunner`, and `UdpSocket` (for example, storage byte/count conservation, routing-table client exclusion, lock/queue health, and unreachable protocol corruption states).
