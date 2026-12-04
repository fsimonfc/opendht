# fragmented-payload-integrity-and-bounded-buffers — Fragmented Large Values Reassemble Exact Payloads With Bounded Partial Buffers

- **Priority:** High
- **Type:** Safety
- **Primary Assertion:** `Always` (`"fragmented_value_reassembles_intact_with_bounded_rx_buffers"`) + `Reachable` (`"out_of_order_early_value_fragment_buffered"`)
- **Surfaced by Focuses:** Focus 1 (Data Integrity), Focus 5 (Resource Boundaries), Focus 9 (Idempotency and Replay)

## Evidence Trail & Relevant Code Paths

Values exceeding `MAX_PACKET_VALUE_SIZE` (`600` bytes, `include/opendht/network_engine.h:491`, up to `MAX_VALUE_SIZE = 64 KiB` and `MAX_MESSAGE_VALUE_SIZE = 56 KiB` per multi-value packet) are split across multiple unacknowledged UDP datagrams (`MTU = 1280` bytes) keyed only by `PartialMessageKey = {SockAddr from, Tid tid}` (`src/network_engine.cpp:512-622`, `1090-1155`, `src/parsed_message.h:139-189`):

1. **Cross-retry `Tid` reuse fragment splicing (`src/network_engine.cpp:376-412, 602-622`, `src/parsed_message.h:139-173`)**:
   - When a client sends `GetValues(tid = T)` and retries after `Node::MAX_RESPONSE_TIME` (`3s + [0, 750ms]`), `NetworkEngine::requestStep` **reuses the exact same `req->tid = T`** (`src/network_engine.cpp:395`).
   - Meanwhile, `partial_messages[{from, T}]` on the receiver survives up to `RX_TIMEOUT = 3s` since the last fragment and `RX_MAX_PACKET_TIME = 10s` overall (`include/opendht/network_engine.h:483-485`).
   - If Attempt 1's `Reply(tid = T)` header arrived (`pmsg.msg != nullptr`) with some fragments missing, and the value on the storage node was edited in the interim, Attempt 2's `Reply(tid = T)` header hits `if (not pmsg.msg) ... else logger_->error("Partial message ... already exists")` (`line 621`) and is **dropped** — while Attempt 2's `"y":"p"` `ValueData` fragments **still get passed into `pmsg.msg->append(*msg)`** (`line 548`)! Any fragment from Attempt 2 landing in an unpopulated offset range `[offset, offset + len) <= pv.total_size` of Attempt 1's `PartialValue` is spliced into Attempt 1's buffer!
2. **Partial buffer memory and cleanup bounds (`src/network_engine.cpp:514-546, 1701-1713`)**:
   - Out-of-order `"y":"p"` fragments arriving before their header are bounded per `(from, tid)` by `RX_MAX_EARLY_PARTS = 98` and `RX_MAX_EARLY_BYTES = 122,912` bytes (`56 KiB + 64 KiB + 32`), and evicted by `maintainRxBuffer` after `RX_TIMEOUT` (`3s`) or `RX_MAX_PACKET_TIME` (`10s`).
   - Note that when `max_req_per_sec = -1` (unlimited rate limit, as used in many test configs), nothing caps the number of distinct `(from, tid)` keys in `partial_messages` during a 10-second window.

## Failure Scenario

1. Writer publishes 8 KiB–60 KiB values (embedding a SHA-256 checksum inside `Value::data` or `user_type`) and edits them under heavy Antithesis UDP packet reordering, duplication, and 20–40% packet drop.
2. Fragments arrive before headers (`early_parts`), duplicate fragments arrive after retries, and `GetValues` retries overlap in-flight `Reply` fragments on the same `Tid`.
3. Either:
   - Cross-attempt fragment splicing produces a corrupted `Value::data` payload that passes MsgPack unpacking (for unsigned values) with mismatched internal SHA-256 digest, or
   - Orphan `partial_messages` entries fail to drain to `0` within `RX_MAX_PACKET_TIME` (`10s`) after traffic stops.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** as an Antithesis assertion. `tests/test_networkengine.cpp` tests single-node mock-socket reassembly (57 KiB value, early parts, oversize parts) without real UDP socket queues (`RX_QUEUE_MAX_DELAY = 650ms`), multi-attempt `GetValues` retries, or concurrent value edits.
- **Workload-side & SUT-side instrumentation**:
  - **Payload integrity**: Stamp every workload `Value` payload (`> 600` bytes, e.g., `2 KiB..48 KiB`) with a deterministic header `(magic, length, sha256(body))`. On every `get` and `listen` receipt across all nodes, verify `sha256(body)` matches: `Always(payload_checksum_valid, "fragmented_value_reassembles_intact_with_bounded_rx_buffers")`.
  - **Buffer cleanup**: After a `> 11s` quiescent window (`> RX_MAX_PACKET_TIME`), assert `NetworkEngine::getPartialCount() == 0` (`include/opendht/network_engine.h:466` already exposes `getPartialCount()`!).

## Key Observations

- `NetworkEngine::getPartialCount()` (`include/opendht/network_engine.h:466`) is already a `public` method used by `tests/test_networkengine.cpp` — making white-box partial-buffer leak checks trivial without altering `NetworkEngine`'s private interface!

## Open Questions

- None

### Investigation Log

#### Can `ParsedMessage::complete()` emit a corrupted `Value` if Attempt 1 and Attempt 2 fragments mix?

- **Examined:** `src/parsed_message.h:75-189`, `src/network_engine.cpp:65-79, 512-622`.
- **Found:** `PartialValue::reassemble()` concatenates `pv.fragments` once `pv.received_bytes == pv.total_size` (`src/parsed_message.h:92-104`), and `complete()` unpacks the MsgPack `Value` map. For signed values, `SecureDht` verifies `checkSignature()` and drops any spliced hybrid. For **unsigned** values of identical `total_size` (e.g., two 4096-byte edits at the same MsgPack header offset!), chunk 0 from Attempt 1 (`header + first ~1200B of v1`) and chunks 1..3 from Attempt 2 (`last ~2900B of v2`) form a **syntactically valid MsgPack `BIN` object** whose `Value::data` silently concatenates the first third of `v1` with the last two-thirds of `v2`!
- **Conclusion:** Confirmed real silent data-corruption mechanism on unsigned multi-MTU edits during `GetValues` retry!
