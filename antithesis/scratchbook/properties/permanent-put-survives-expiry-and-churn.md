# permanent-put-survives-expiry-and-churn — Permanent Puts Survive Value TTL Expiry and Replica Churn

- **Priority:** High
- **Type:** Safety
- **Primary Assertion:** `Always` (`"permanent_put_retrievable_beyond_ttl"`) + `Reachable` (`"permanent_put_refresh_404_reannounce_reached"`)
- **Surfaced by Focuses:** Focus 1 (Data Integrity), Focus 3 (Failure Recovery), Focus 4 (Protocol Contracts), Focus 7 (Distributed Coordination)

## Evidence Trail & Relevant Code Paths

When `DhtRunner::put` is called with `permanent = true`, OpenDHT claims to keep the value republished in the DHT indefinitely until `cancelPut` or node shutdown (`include/opendht/dhtrunner.h:225`). Inspection of the refresh/re-announce state machine uncovered two severe protocol bugs on the refresh path:

1. **Silent `Refresh` false-positive when key `h` holds multiple values or listeners (`src/dht.cpp:2847-2893`)**:
   - In `Dht::searchSendAnnounceValue` (`src/dht.cpp:645-709`), a permanent put first queries each synced replica with `SELECT id, seq`. Once acknowledged, it schedules refresh at `vid_ack.reply_time + type.expiration - REANNOUNCE_MARGIN (10s)` (`src/dht.cpp:690`). On subsequent ticks where `v.seq <= remote_seq`, it sends `Refresh` (`sendRefreshValue`, `"q":"refresh"`), relying on `Error 404 NOT_FOUND` (`src/dht.cpp:696-701`) to fall back to a full `AnnounceValue` if the remote copy expired.
   - However, on the storage node, `Dht::onRefresh` calls `storageRefresh(id, vid)` (`src/dht.cpp:2853, 2863-2893`):
     ```cpp
     auto s = store.find(id);
     if (s != store.end()) {
         // ... notifies remote & local listeners that vid was refreshed BEFORE checking refresh()!
         auto refresh = s->second.refresh(id, now, vid, types);
         if (refresh.first) { ... }
     }
     return s != store.end();
     ```
   - If `vid` already expired on the replica (e.g., transient packet loss delayed `Refresh` by `> 10s`), **as long as `store[id]` still exists** (because another value `vid2` or an active listener is registered on `id`), `s != store.end()` is **true**! `onRefresh` returns `Reply` (`200 OK`) instead of `404 NOT_FOUND`, never re-stores `vid`, and even emits phantom `tellListenerRefreshed` notifications for the non-existent `vid`!
2. **Unhandled `Error 401 UNAUTHORIZED` on `Refresh` (`src/network_engine.cpp:662, 678-695`)**:
   - If a value type has `expiration > 30 min` (or secret rotation happens twice before refresh), the replica replies to `Refresh` with `Error 401 UNAUTHORIZED` (`src/dht.cpp:2849`).
   - `NetworkEngine::process` calls `node->received(now, req)` at line `662` (which erases `req->tid` from `node->requests_`), then checks line `680`: `(code == NOT_FOUND && type == Refresh) || (code == UNAUTHORIZED && (type == AnnounceValue || type == Listen))`.
   - **`UNAUTHORIZED && Refresh` is missing!** `req` stays `PENDING` in `scheduler` without its `tid` in `node->requests_`, retries 3 times with ignored replies, and marks the entire `Node` expired!

*(Supplemental RFC draft `doc/opendht-core-protocol.md` §5.6 flagged both `storageRefresh` returning `s != store.end()` and `Refresh + 401`; both were independently verified line-by-line in `src/dht.cpp` and `src/network_engine.cpp`.)*

## Failure Scenario

1. Register a short-TTL `ValueType` (e.g., `expiration = 15s`, since `REANNOUNCE_MARGIN = 10s`) across all nodes.
2. Node `A` puts permanent value `v1` (`permanent = true`) on key `h`, and Node `B` either listens on `h` or puts a longer-lived value `v2` on `h` so `store[h]` on replica `R` remains non-empty.
3. Antithesis injects a `> 6s` packet drop window between `A` and `R` spanning `T = 5s..16s`. `v1` expires in `R`'s `Storage` at `T = 15s`, while `store[h]` remains in `R->store` due to `v2` or the listener.
4. Faults heal (`ANTITHESIS_STOP_FAULTS`). If `A`'s `Refresh` arrives on `R` after `v1` expired (before re-probing `SELECT id, seq`, or in Flight), `R::storageRefresh` returns `true` without `v1` in storage! When `A` disconnects or another node `C` queries `R`, `v1` has vanished from `R`.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** across both production code and `tests/` (existing tests do not exercise permanent-put refresh across `expiration` with co-located keys/listeners under packet loss).
- **Workload-side instrumentation**:
  Register a custom `ValueType` (`id = 100`, `expiration = 15s`) on every node in the test cluster. Have nodes publish permanent values (`permanent = true`) **both on isolated keys and on keys co-hosting a longer-lived sibling value `v2` (`USER_DATA`, `10m`) and an active listener** (specifically exercising `Dht::storageRefresh` `s != store.end()` at `src/dht.cpp:2863-2893`). After faults are paused (`ANTITHESIS_STOP_FAULTS`), convergence settles, and `elapsed > 2 * expiration` (`> 30s`), provided **either the uncanceled permanent writer remained alive OR at least one replica that acked `v1` survived without restart**, query `h` from an independent node (`Where().id(v1->id)`) and assert `Always(!fetched.empty() && fetched[0]->data == expected, "permanent_put_retrievable_beyond_ttl")`.
- **Optional SUT-side instrumentation**:
  Emit `Reachable("permanent_put_refresh_404_reannounce_reached")` in `Dht::searchSendAnnounceValue`'s `NOT_FOUND` fallback (`src/dht.cpp:696-701`), and in `Dht::storageRefresh` (`src/dht.cpp:2885`) assert consistency between `refresh.first != nullptr` and the boolean return value of `storageRefresh`.

## Key Observations & Configuration Dependencies

- Default `USER_DATA.expiration` is `10 minutes` (`include/opendht/value.h:97`), which is slow for short Antithesis runs. Registering a custom `ValueType` with `expiration = 15s` exercises multiple full `announce -> probe -> refresh` cycles per minute with zero production code edits (`REANNOUNCE_MARGIN = 10s`, so `expiration` must exceed `10s`).

## Open Questions

- None

### Investigation Log

#### Does `permanent = true` re-probe `SELECT id, seq` before every `Refresh`, or can `Refresh` execute directly against an expired replica entry?

- **Examined:** `src/dht.cpp:645-715` (`searchSendAnnounceValue`), `src/dht.cpp:2847-2893` (`onRefresh`, `storageRefresh`).
- **Found:** On each `vid_ack.refresh` timer callback (`src/dht.cpp:691-693`), `vid_ack.req.reset()` clears `vid_ack.req`, so `searchSendAnnounceValue` first sends `sendGetValues(..., Select().field(Id).field(SeqNum).where(Id, v.id))` (`lines 651-664`). Only if `GetValues` returns a tuple with `seq >= v.seq` does `Dht` call `sendRefreshValue` (`line 685`)! However, if `v1` expires in the RTT window *between* `R` answering `SELECT id, seq` and `R` receiving `Refresh` (e.g., under asymmetric packet delay near `REANNOUNCE_MARGIN`), `storageRefresh` hits `s != store.end() == true` with `refresh.first == nullptr`, silently dropping `v1` until the next full expiration cycle! Moreover, any direct `Refresh` RPC from a proxy/peer hits `storageRefresh` directly.
- **Conclusion:** Question resolved from primary source; timing window documented above.
