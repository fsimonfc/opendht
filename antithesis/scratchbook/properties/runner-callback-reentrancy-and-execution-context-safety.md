# runner-callback-reentrancy-and-execution-context-safety — `DhtRunner` Callback Re-Entrancy & `ExecutionContext` Teardown Safety

- **Priority:** High (`P1`)
- **Type:** Safety + Liveness
- **Primary Assertion:** `Sometimes` (`"reentrant_callback_and_context_stop_complete_without_hang"`) + `Always` (`"execution_context_never_runs_tasks_after_stop_or_leaks_count"`)
- **Surfaced by Focuses:** Evaluation Gap G2 (Wildcard Lens #1 + Coverage Balance Lens #3 — `DhtRunner` callback `dht_mtx` contract & `ExecutionContext::SharedState` teardown)

## Evidence Trail & Relevant Code Paths

Two foundational concurrency mechanisms coordinate caller threads, callbacks, and async worker tasks across `DhtRunner`, `DhtProxyServer`, and `DhtProxyClient`:

1. **Non-Recursive `DhtRunner::dht_mtx` Held Across All Inline Callbacks (`include/opendht/dhtrunner.h:473`, `src/dhtrunner.cpp:216-218, 405-670`)**:
   - `dht_thread` acquires `std::unique_lock lk(dht_mtx)` (`mutable std::mutex`, **non-recursive**) for the entire execution of `DhtRunner::loop_()` (`src/dhtrunner.cpp:217-218`).
   - Every inline callback fired during `loop_()` — `get`, `put`, `listen`, `statusChangedCallback` (`src/dhtrunner.cpp:798`), `publicAddressChangedCb`, and `shutdownCallbacks_` — executes on `dht_thread` **while `dht_mtx` is locked**!
   - Async queue operations (`get`, `put`, `listen`, `cancelListen`, `bootstrap`) lock `storage_mtx` and are safe to enqueue re-entrantly **provided the callback does not call `.get()` on the returned `std::future`** (which deadlocks `dht_thread` waiting for itself to drain `pending_ops`).
   - However, **~35 synchronous `DhtRunner` public methods lock `dht_mtx`** (`getNodeInfo`, `getNodesStats`, `getStoreSize`, `getBound`, `getBoundPort`, `exportNodes`, `exportValues`, `findCertificate`, `registerCertificate`, `registerType`, `setLoggers`, `publicAddresses`, `join`, etc.). Calling any of them from inside any `DhtRunner` callback **deterministically self-deadlocks `dht_thread` forever**!
2. **Three Races/Hangs in `ExecutionContext::SharedState` (`include/opendht/thread_pool.h:122-160`)**:
   `ExecutionContext` manages async tasks on `ThreadPool::computation()` and `ThreadPool::io()` for `DhtRunner::bootstrap(host, service)` and `DhtProxyServer` / `DhtProxyClient` (`Stoppable` session teardown):
   - **`destroy(wait = false)` (`stop()`) runs queued tasks after `stop()` (`thread_pool.h:133-137`)**: `destroy(false)` sets `shutdown_ = true`, waits on `cv.wait(lock, [this] { return ongoingTasks == 0; })` **before** setting `destroyed = true`! While waiting for `ongoingTasks == 0`, worker threads pop already-queued `pendingTasks` and execute `task()` because `destroyed` is still `false`!
   - **`ongoingTasks` counter leak on `destroyed` early return (`thread_pool.h:142-149`)**:
     ```cpp
     {
         std::lock_guard lock(mtx);
         pendingTasks--;
         ongoingTasks++;
     }
     if (destroyed)
         return;
     ```
     When `destroyed == true`, `run()` increments `ongoingTasks++` and **returns early without decrementing `ongoingTasks--` or notifying `cv`**, permanently corrupting `ongoingTasks`!
   - **Exception-unsafe `task()` hangs destructor (`thread_pool.h:150-155`)**: If `task()` throws, `ongoingTasks--` and `cv.notify_all()` are skipped, hanging any `destroy()` caller indefinitely.

## Failure Scenario

1. **Scenario A (Callback Re-Entrancy)**: A `statusChangedCallback` or `listen` callback invokes `runner.getNodeInfo()` / `runner.getNodesStats()` (or blocks on `runner.get(k).get()`), immediately deadlocking `dht_thread` on `dht_mtx`. Even for async-only re-entrant chaining (`listen` callback calling async `put`, `get`, and `cancelListen`), `storage_mtx` vs. `dht_mtx` ordering and `ongoing_ops` accounting under concurrent `shutdown()` are stressed.
2. **Scenario B (`ExecutionContext` / Proxy Session Stop)**: Under rapid `DhtRunner::bootstrap("dht-bootstrap", "4222")` + `DhtProxyServer` / `DhtProxyClient` session creation and abrupt `stop()` (`destroy(false)`), worker threads hit `if (destroyed) return;` (leaking `ongoingTasks++`) or execute session callbacks after `stop()` already returned and freed session resources!

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** — neither `tests/tests_runner.cpp` nor `tests/test_dhtproxy.cpp` tests callback re-entrancy or `ExecutionContext::stop()` (`destroy(false)`) races under load.
- **Workload-side & SUT-side assertions**:
  - SUT-side `Always` in `ExecutionContext::SharedState` (`include/opendht/thread_pool.h:136-155`): `Always(!stop_completed || !executing_task, "execution_context_never_runs_tasks_after_stop_or_leaks_count")` and `Always(ongoingTasks == 0, ...)` after `destroy()` returns.
  - Workload-side liveness `Sometimes`: Chained async operations (`listen` -> async `put` -> async `get` -> `cancelListen`) and rapid `DhtProxyClient` / `bootstrap(host, service)` start/stop cycles complete within bounded watchdog time (`Sometimes(cycle_completed_within_5s, "reentrant_callback_and_context_stop_complete_without_hang")`).
  - *Harness design guard*: Antithesis workload callbacks MUST NOT call `dht_mtx`-locking `DhtRunner` getters inline unless specifically testing a fix for `dht_mtx` re-entrancy!

## Open Questions

- Is calling synchronous `DhtRunner` inspection methods (`getNodeInfo`, `getNodesStats`, `getBoundPort`, `findCertificate`) from inside `DhtRunner` callbacks (`statusChangedCallback`, `ValueCallback`, `DoneCallback`) intended to be supported (e.g., via `std::recursive_mutex` or releasing `dht_mtx` before invoking user callbacks), or documented as undefined behavior / caller deadlock? `(needs human input)`

### Investigation Log

#### Which `DhtRunner` methods deadlock if called from a `DhtRunner` callback?

- **Examined:** `include/opendht/dhtrunner.h:473`, `src/dhtrunner.cpp:216-243, 320-690, 706-875`.
- **Found:** `dht_mtx` is `mutable std::mutex` (`dhtrunner.h:473`) held by `dht_thread` for all of `loop_()` (`dhtrunner.cpp:217`). Queueing async ops (`get`, `put`, `listen`, `cancelListen`, `cancelPut`, `bootstrap(SockAddr)`, `connectivityChanged`, `shutdown`) only acquires `storage_mtx` (`dhtrunner.cpp:312, 790-870`), whereas 35 inspection/registration/lifecycle methods (`join`, `getBound`, `getBoundPort`, `dumpTables`, `getStoreSize`, `setStorageLimit`, `exportNodes`, `exportValues`, `setLoggers`, `getNodesStats`, `getNodeInfo`, `getPublicAddress` sync, `registerType`, `registerCertificate`, `findCertificate`, etc.) acquire `std::lock_guard lck(dht_mtx)` directly and immediately deadlock on `dht_thread`.
- **Not found:** Any documentation warning in `include/opendht/dhtrunner.h` prohibiting calling `getNodeInfo()` / `getNodesStats()` / `findCertificate()` inside callbacks.
- **Conclusion:** Tagged `(needs human input)` on whether `DhtRunner` intends to support synchronous inspection inside callbacks; confirmed the 3 `ExecutionContext::SharedState` bugs in `include/opendht/thread_pool.h:122-160`.
