# persisted-state-survives-restart — Exported/Persisted Values and Routing State Survive Node Restart Within TTL

- **Priority:** High (`P1` — promoted during evaluation due to high Antithesis container-kill/crash-truncation value and zero CppUnit crash persistence tests)
- **Type:** Safety
- **Primary Assertion:** `AlwaysOrUnreachable` (`"persisted_unexpired_values_survive_restart"`)
- **Surfaced by Focuses:** Focus 3 (Failure Recovery), Focus 8 (Lifecycle Transitions), Focus 10 (Version Compatibility)

## Evidence Trail & Relevant Code Paths

OpenDHT supports state persistence across restarts via `Config::persist_path` (`Dht::saveState` / `Dht::loadState`, `src/dht.cpp:2915-2960`) and programmatic snapshots via `DhtRunner::exportValues()` / `importValues()` and `exportNodes()` / `bootstrap(nodes)` (`src/dht.cpp:2396-2510`).

Tracing `exportValues()` and `importValues()` (`src/dht.cpp:2396-2476`) alongside `storageStore()` (`src/dht.cpp:1426-1445`) reveals:
1. **Wall-clock conversion (`src/dht.cpp:2408, 2415`, `src/utils.cpp:241-290`)**:
   `exportValues()` serializes `v.created` and `v.expiration` as `system_clock::time_point` (`msgpack::type::EXT`), while retaining backward-compatible support for legacy raw integer `steady_clock` ticks (`uses_system_time == false`, `src/dht.cpp:2434-2454`).
2. **Silent loss/demotion of `permanent` values on `importValues` (`src/dht.cpp:2461-2467`, `1435-1439`)**:
   - A permanent local value is stored with `v.expiration = time_point::max()`.
   - `exportValues()` maps `time_point::max()` -> `system_clock::time_point::max()`, and `importValues()` maps it back to `expiration = time_point::max()`.
   - **However**, `importValues()` calls `storageStore(value.first, ..., val_time, store_addr, false /* permanent! */, expiration)` (`src/dht.cpp:2466`)!
   - Inside `storageStore` (`src/dht.cpp:1436-1438`):
     ```cpp
     else if (not permanent)
         expiration = std::min(expiration, created + getType(value->type).expiration);
     if (expiration < now)
         return false;
     ```
   - Because `permanent` is passed as `false`, `expiration` is clamped down from `time_point::max()` to `created + type.expiration`! Any permanent value older than `type.expiration` (`10 minutes` for `USER_DATA`) is **silently dropped on restart**, and any permanent value younger than `type.expiration` is silently demoted to an expiring one-shot value!
3. **Crash vs. graceful `saveState` non-atomic in-place write (`src/dht.cpp:2915-2923`)**:
   `Dht::saveState` opens `std::ofstream file(path);` directly on `path` (truncating in place without writing a temporary file + `fsync` + `rename`, and without `std::ios::binary` unlike `loadState` at line `2933`). A container kill mid-`saveState` destroys the previous valid state file!

## Failure Scenario

1. Node `N` configured with `persist_path` (or explicit `exportValues`/`importValues`) stores both non-permanent values (with remaining TTL) and permanent values (`permanent = true`), then runs past `type.expiration` (e.g., `15s` custom `ValueType`).
2. `N` shuts down cleanly (calling `saveState`) or crashes during `saveState`, then restarts with `loadState`.
3. On restart, `N` has silently lost its permanent values (`created + expiration < now`), or if killed mid-write, `loadState` encounters a truncated MsgPack file.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** as an Antithesis assertion. `tests/test_dhtrunner.cpp` tests `exportValues`/`importValues` immediately after `put` (before `type.expiration` elapses) and checks remote quota limits on import, so it misses the `created + type.expiration < now` permanent-value drop and mid-write crash truncation.
- **Workload-side instrumentation**:
  On restart of a node that completed a clean `exportValues()` / `saveState()` before stopping, check every previously exported value whose original `expiration > restart_now` (and within configured quotas): assert `AlwaysOrUnreachable` (`"persisted_unexpired_values_survive_restart"`) that local `get` recovers the exact `Value` (`id`, `seq`, `data`), and under crash kills verify `loadState` never throws an unhandled exception preventing node startup.

## Open Questions

- Is `exportValues()` / `saveState()` intended to preserve `permanent = true` across restarts, or are applications expected to re-issue `put(..., permanent = true)` manually on startup? `(needs human input)`

### Investigation Log

#### How does `saveState` / `loadState` write files, and is `permanent = true` persisted anywhere else?

- **Examined:** `src/dht.cpp:2396-2476` (`exportValues`, `importValues`), `src/dht.cpp:1426-1445` (`storageStore`), `src/dht.cpp:2915-2960` (`saveState`/`loadState`), `src/dht_proxy_server.cpp:381-440` (`saveState`/`loadState`).
- **Found:** `exportValues()` explicitly serializes `v.expiration` as the 4th MsgPack array element (`pk.pack(to_system_time(v.expiration, now, system_now))`), and `utils.cpp:243, 272` has dedicated special cases preserving `time_point::max() <-> system_clock::time_point::max()`. That special-case code in `utils.cpp` proves `exportValues`/`importValues` was written expecting `time_point::max()` (permanent values) to round-trip, which `storageStore(..., permanent=false, expiration)` inadvertently defeats at `src/dht.cpp:1437`! Meanwhile, active `Search::announce` refresh jobs are not serialized in `exportValues()`, whereas `DhtProxyServer` *does* persist its `puts_` separately when configured.
- **Not found:** Explicit documentation in `dhtrunner.h` stating whether local `DhtRunner` restarts should re-announce permanent values automatically or only retain them in local `Storage`.
- **Conclusion:** Tagged `(needs human input)` on whether `importValues` should pass `permanent = (expiration == time_point::max())` and/or re-establish network re-announcement, while unexpired one-shot persistence is unambiguously `AlwaysOrUnreachable`.
