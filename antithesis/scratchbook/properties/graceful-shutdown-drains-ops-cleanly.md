# graceful-shutdown-drains-ops-cleanly — `shutdown()` and `ExecutionContext::stop()` Drain In-Flight Work Without Hangs or Use-After-Shutdown

- **Priority:** Medium
- **Type:** Safety
- **Primary Assertion:** `Always` (`"shutdown_and_join_complete_cleanly_without_race_or_hang"`)
- **Surfaced by Focuses:** Focus 2 (Concurrency), Focus 8 (Lifecycle Transitions)

## Evidence Trail & Relevant Code Paths

Inspecting the lifecycle teardown paths in `DhtRunner` (`src/dhtrunner.cpp`) and `ThreadPool` / `ExecutionContext` (`include/opendht/thread_pool.h`) uncovered four concrete concurrency defects during concurrent operation submission and shutdown:

1. **`DhtRunner::cancelPut` Bypasses Shutdown State & `ongoing_ops` Barrier (`src/dhtrunner.cpp:855-867`)**:
   Compare `cancelListen` (`src/dhtrunner.cpp:832-853`) with `cancelPut` (`lines 855-867`):
   - `get`, `put`, `listen`, and `cancelListen` all lock `dht_mtx`, check `if (running != State::Running) return;`, and increment `ongoing_ops++` (which `checkShutdown()` at `lines 320-335` waits to hit `0` before completing shutdown!).
   - **`cancelPut` locks `dht_mtx`, does NOT check `running != State::Running`, and does NOT increment `ongoing_ops`** — pushing a lambda capturing `this` (`dht_->cancelPut(h, vid)`) onto `pending_ops` even while `running == State::Stopping` or `State::Idle` (after `dht_.reset()` in `join()` -> **null-pointer dereference if `loop_()` ever runs again or leaked op executes during teardown**)!
2. **Unsynchronized `statusCbs` Vector Mutation (`include/opendht/dhtrunner.h:471`, `src/dhtrunner.cpp:735`)**:
   `DhtRunner::setOnStatusChanged` (`dhtrunner.h:471`) calls `statusCbs.emplace_back(std::move(cb))` **without locking `dht_mtx`**, racing directly with `dht_thread` iterating `for (auto& cb : statusCbs)` in `loop_()` (`src/dhtrunner.cpp:735`) (vector reallocation UB / crash).
3. **`ExecutionContext::SharedState` Counter Leak & Order Inversion (`include/opendht/thread_pool.h:129-160`)**:
   ```cpp
   void destroy(bool wait = true) {
       std::unique_lock l(mtx);
       if (wait) {
           cv.wait(l, [this] { return pendingTasks == 0 && ongoingTasks == 0; });
       } else {
           cv.wait(l, [this] { return ongoingTasks == 0; });
       }
       destroyed = true;
   }
   ```
   - **Bug A**: When `stop()` calls `destroy(false)` (`line 175`), it waits for `ongoingTasks == 0` **before** setting `destroyed = true`! While waiting, queued `pendingTasks` continue starting and incrementing `ongoingTasks`, defeating `stop()`!
   - **Bug B**: In `run()` (`lines 145-149`), `ongoingTasks++; if (destroyed) return;` **returns without decrementing `ongoingTasks--` and without `cv.notify_all()`**! If any task runs after `destroyed = true` was set, `ongoingTasks` is permanently `>= 1`; if `destroy()` were ever called again or waited on `ongoingTasks`, it would hang forever!
   - **Bug C**: `l.unlock(); task(); l.lock(); ongoingTasks--;` (`lines 151-154`) is **not exception-safe**: if `task()` throws, `ongoingTasks` never decrements and `~ExecutionContext()` deadlocks permanently in `cv.wait`!

## Failure Scenario

1. Multiple client threads submit `get`, `put`, `listen`, `cancelListen`, `cancelPut`, and `enableProxy` while another thread initiates `runner.shutdown(shutdown_cb)` followed by `runner.join()`.
2. A concurrent `cancelPut` slips into `pending_ops` during `State::Stopping`/`Idle`, or `ExecutionContext` tasks race with `stop()` / destructor, causing a segfault, sanitizer race, missing `shutdown_cb`, or hung `join()`.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** as an Antithesis assertion (`tests/test_threadpool.cpp` only tests basic task completion without concurrent `stop()` or exceptions; `tests/test_dhtrunner.cpp` calls `shutdown()`/`join()` sequentially in `tearDown()`).
- **Workload-side instrumentation**:
  Run node-churn cycles where worker threads hammer `get`/`put`/`cancelPut`/`listen`/`cancelListen` concurrently with `runner.shutdown(cb)` + `runner.join()` (monitored by a bounded timeout watchdog) and `DhtRunner` re-`run()`. Assert `Always(shutdown_cb_invoked_exactly_once && join_completed_within_bound, "shutdown_and_join_complete_cleanly_without_race_or_hang")`, and compile the SUT container with `OPENDHT_SANITIZE=ON` (ASan/UBSan) or TSan in a dedicated build variant where compatible with Antithesis.

## Open Questions

- None

### Investigation Log

#### Does `DhtRunner::join()` reset `dht_` while `pending_ops` can still hold lambdas from `cancelPut`?

- **Examined:** `src/dhtrunner.cpp:250-340` (`join`, `shutdown`, `checkShutdown`), `src/dhtrunner.cpp:670-745` (`loop_`), `src/dhtrunner.cpp:855-867` (`cancelPut`).
- **Found:** `join()` sets `running = State::Idle`, joins `dht_thread`, clears `pending_ops` and `pending_ops_prio` (`lines 268-269`), and calls `dht_.reset()`. However, if `cancelPut` is called *between* `checkShutdown()` completing (`ongoing_ops == 0`) and `join()` acquiring `dht_mtx`, `loop_()` may still execute one more iteration while `dht_` is shutting down, or if `cancelPut` is called *after* `join()` (`State::Idle` with `dht_ == nullptr`) and `run()` is later called again on the same `DhtRunner`, a stale `cancelPut` from the *previous* session executes against the *new* `Dht` instance!
- **Conclusion:** Confirmed lifecycle bug in `DhtRunner::cancelPut`; documented for test workload (`join()` -> `cancelPut()` -> `run()` reuse sequence).
