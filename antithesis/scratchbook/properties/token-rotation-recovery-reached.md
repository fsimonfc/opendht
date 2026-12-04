# token-rotation-recovery-reached — Token-Flush and Refresh-404 Re-Announce Paths Are Exercised

- **Priority:** Medium
- **Type:** Reachability
- **Primary Assertion:** `Reachable` (`"dht_token_flush_and_refresh_404_recovery_exercised"`)
- **Surfaced by Focuses:** Focus 3 (Failure Recovery), Focus 4 (Protocol Contracts)

## Evidence Trail & Relevant Code Paths

OpenDHT's long-lived state machines (`SearchNode::listenStatus` and `Search::announce` with `permanent = true`) have two critical recovery branches that **never execute in normal short-lived tests**:

1. **Token Flush Recovery (`Dht::onError` with `DhtProtocolException::UNAUTHORIZED`, `src/dht.cpp:2513-2536`)**:
   - Storage nodes rotate their 64-bit write-token secrets via `Dht::rotateSecrets()` on a randomized `15–45 minute` schedule (`uniform_duration_distribution<>(minutes(15), minutes(45))`, `src/dht.cpp:1596-1603`), keeping one `old_secret` so tokens remain valid for `30–90 minutes`.
   - Consequently, in any Antithesis test run shorter than `30 minutes` where nodes do not restart on the same `(IP, port)` with fresh random secrets, `Error 401 UNAUTHORIZED` (`Token flush`) **will never be reached at all**!
   - Conversely, restarting a container on the same static `(IP, port)` (without persisting secrets — note `DhtState` at `src/dht.cpp:2907` persists `id, nodes, values`, **NOT `secret` or `old_secret`**!) immediately invalidates every peer's cached `SearchNode::token` for that `(IP, port)` and triggers `Error 401 UNAUTHORIZED` on the very next `AnnounceValue`, `Listen`, or `Refresh`!
2. **Permanent-Put `Refresh -> 404 NOT_FOUND -> AnnounceValue` Fallback (`src/dht.cpp:696-702`)**:
   - Only executes when a permanent put already succeeded once (`vid_ack.req` completed), `type.expiration - REANNOUNCE_MARGIN` elapsed, `Refresh` was sent, and the remote copy had already been evicted/expired (e.g., via container restart without persistence, remote `max_store_size` quota eviction, or packet-delay window).

## Failure Scenario (Silent Unexercised Code)

Without an explicit `Reachable` check, an Antithesis campaign running 3–10 minute scenarios with random ephemeral ports and default 10-minute `USER_DATA` TTLs could report "all safety properties green" while having executed **zero** `401 Token flush` recoveries (`src/dht.cpp:2513`) and **zero** `404 Refresh` re-announcements (`src/dht.cpp:696`)!

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** in both production code and `tests/` (`grep` across `tests/` confirms neither `"Token flush"` nor `"Returned error 404"` is explicitly asserted in any CppUnit suite).
- **Assertion choice (`Reachable`)**: Per `references/property-catalog.md`, use two distinct, unique `Reachable` markers on the SUT side (never reusing the same message at two callsites):
  1. `REACHABLE("dht_on_error_unauthorized_token_flush_reached")` inside `Dht::onError` (`src/dht.cpp:2514`) after token flush reschedules `nextSearchStep`.
  2. `REACHABLE("dht_permanent_put_refresh_404_reannounce_reached")` inside `Dht::searchSendAnnounceValue`'s `on_expired` / `404` fallback (`src/dht.cpp:696-702`) when `Refresh` falls back to `AnnounceValue`.
  *(If SUT C++ code is kept unmodified in Phase 1, the workload harness can observe custom `dht::Logger` messages matching `"[node ...] Token flush"` and `"Returned error 404: storage not found"` and emit those two `Reachable` markers from the driver.)*

## Key Observations

- Restarting a `dhtnode` container on a **fixed static IP and UDP port** (e.g., `4222`) without `persist_path` (or with `persist_path`, since `DhtState` does not save `secret`!) deterministically exercises `401 UNAUTHORIZED` within seconds — no 30-minute wait required!

## Open Questions

- None

### Investigation Log

#### Does `Dht::saveState` persist `secret` and `old_secret` across node restarts?

- **Examined:** `src/dht.cpp:2905-2960` (`DhtState`, `saveState`, `loadState`), `src/dht.cpp:2045-2051` (`Dht::Dht` constructor).
- **Found:** `DhtState` (`src/dht.cpp:2905-2913`) only serializes `{v, id, nodes, values}`. On restart, `Dht::Dht` generates fresh random `secret` and `old_secret` (`lines 2046-2047`) while restoring the same `myid` (`line 2948`)! That means restarting a persisted node on the same `(IP, port)` preserves its `InfoHash` (`myid`) while invalidating every peer's cached write token — immediately driving `401 UNAUTHORIZED` token-flush and `Refresh` paths!
- **Conclusion:** Confirmed fast, zero-code-change trigger for exercising `401` and `404` recovery in short Antithesis runs.
