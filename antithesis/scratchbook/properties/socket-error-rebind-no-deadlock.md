# socket-error-rebind-no-deadlock — UDP Socket Error Recovery and Connectivity Changes Complete Without Deadlock

- **Priority:** High
- **Type:** Safety
- **Primary Assertion:** `AlwaysOrUnreachable` (`"udp_socket_error_recovery_and_rebind_completes_without_deadlock"`) + `Reachable` (`"udp_socket_error_reopen_path_reached"`)
- **Surfaced by Focuses:** Focus 2 (Concurrency), Focus 3 (Failure Recovery), Focus 8 (Lifecycle Transitions)

## Evidence Trail & Relevant Code Paths

Inspecting `UdpSocket` in `src/network_utils.cpp:150-325` and `include/opendht/network_utils.h:106-125` revealed two severe threading/locking defects triggered when `sendto()` encounters socket errors or rebinding races with inbound UDP packets:

1. **Guaranteed Recursive Self-Deadlock + Lock-Order `join()` Deadlock in `UdpSocket::sendTo` (`src/network_utils.cpp:176-184`)**:
   ```cpp
   if (rc == -1) {
       int err = errno;
       if (err == EPIPE || err == ENOTCONN || err == ECONNRESET) {
           if (logger)
               logger->error("Socket error: {}, reopening socket", strerror(err));
           std::lock_guard lk(lock);
           openSockets(bound4, bound6);
           return sendTo(dest, data, size, hinted);
       }
   ```
   Look at **both** deadlocks inside those 6 lines:
   - **Deadlock A (ABBA Lock + Thread Join)**: `sendTo` (running on `dht_thread`) acquires `std::lock_guard lk(lock)` (`std::mutex lock`, non-recursive, `include/opendht/network_utils.h:122`), then calls `openSockets(bound4, bound6)` (`line 193`) -> `stop()` (`line 317`). Inside `stop()`, `if (rcv_thread.joinable()) rcv_thread.join();` (`line 327`) blocks waiting for `rcv_thread` to exit **while `dht_thread` holds `lock`**. If `rcv_thread` just read a packet (`line 289`) and entered `onReceived(std::move(pkts))` (`include/opendht/network_utils.h:109`), `onReceived` executes `std::lock_guard lk(lock);` -> **`rcv_thread` blocks forever waiting for `lock`, while `dht_thread` holds `lock` waiting to `join()` `rcv_thread`!**
   - **Deadlock B (100% Deterministic Recursive Lock on `sendTo` Retry)**: Even if `rcv_thread` was idle in `poll()` and exited via `stop_writefd` without calling `onReceived`, line `182` then recursively calls `return sendTo(dest, data, size, hinted);` **while `lk(lock)` is still in scope**! If the recursive `sendTo` hits `EPIPE`/`ENOTCONN`/`ECONNRESET` a second time, `std::lock_guard lk(lock)` locks the already-held non-recursive `std::mutex` on the same thread -> **guaranteed undefined behavior / `EDEADLK` self-hang**!
2. **Data Race on `s4`, `s6`, `bound4`, `bound6` (`src/network_utils.cpp:150-165 vs 193-235, 317-332`)**:
   `sendTo` reads `s4` and `s6` (`int`, not `std::atomic<int>`) without holding `lock`, racing with `stop()` / `openSockets()` closing and reassigning `s4` and `s6` from another thread if `openSockets` or `stop` is called externally.

## Failure Scenario

1. Antithesis or container network reconfiguration resets an interface/route or triggers ICMP port-unreachable / socket reset (`ECONNRESET` / `ENOTCONN` / `EPIPE` on `sendto`) while `rcv_thread` is actively receiving UDP traffic from other containers, or `DhtRunner::connectivityChanged()` runs under heavy UDP load.
2. `dht_thread` enters `sendTo` error recovery (`line 180`), locks `UdpSocket::lock`, and calls `openSockets` -> `stop()` -> `rcv_thread.join()` just as `rcv_thread` invokes `onReceived()`.
3. Both `dht_thread` and `rcv_thread` freeze permanently; every future `DhtRunner` operation queues onto `pending_ops` forever and `DhtRunner::join()` hangs infinitely.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** across the entire repository (`tests/` never injects `ECONNRESET`/`ENOTCONN`/`EPIPE` on `UdpSocket::sendTo` or stresses `openSockets()` against active `rcv_thread` packet floods).
- **Workload-side & SUT-side instrumentation**:
  - **Watchdog / Liveness-bounded safety check**: Run a lightweight watchdog thread (outside `dht_thread`) tracking a `std::atomic<steady_clock::time_point> last_dht_loop_tick` updated on every iteration of `DhtRunner::loop_()`. Whenever socket recovery (`openSockets` / `connectivityChanged`) runs, assert `AlwaysOrUnreachable(now - last_dht_loop_tick < 10s, "udp_socket_error_recovery_and_rebind_completes_without_deadlock")`.
  - **SUT-side guard & reachability**: Emit `Reachable("udp_socket_error_reopen_path_reached")` at `src/network_utils.cpp:178` (because virtual packet drops alone may not surface local kernel `EPIPE`/`ENOTCONN`/`ECONNRESET` without explicit container interface down/up or netfilter `REJECT --reject-with icmp-port-unreachable` test commands!) and assert `Unreachable` or `Always(std::this_thread::get_id() != lock_holder_tid)` before acquiring `UdpSocket::lock`.

## Key Observations

- On Linux UDP sockets, `ECONNRESET` typically surfaces on connected UDP sockets or `IP_RECVERR` setups, whereas `ENOTCONN` / `EPIPE` can surface under specific container namespace/netfilter teardowns or custom `DatagramSocket` wrappers. Exercising `connectivityChanged()` concurrently with packet storms also stresses `Dht` + socket reset paths.

## Open Questions

- None

### Investigation Log

#### Does `DhtRunner::connectivityChanged()` call `UdpSocket::openSockets()`, or only `Dht::connectivityChanged()`?

- **Examined:** `src/dhtrunner.cpp:869-883` (`connectivityChanged`), `src/dht.cpp:80-115` (`Dht::connectivityChanged`), `src/network_utils.cpp:176-235, 317-335`.
- **Found:** `DhtRunner::connectivityChanged()` (`src/dhtrunner.cpp:872`) enqueues `dht_->connectivityChanged()` onto `pending_ops_prio` on `dht_thread`, which resets bucket/search timers, clears `partial_messages`, and restarts `bootstrap()` **without** reopening `UdpSocket`. The only production caller of `UdpSocket::openSockets()` after startup is `UdpSocket::sendTo()` (`src/network_utils.cpp:181`) upon `EPIPE || ENOTCONN || ECONNRESET` (plus initial `DhtRunner::run` and final `DhtRunner::join` -> `stop()`).
- **Conclusion:** Confirmed exact trigger path (`sendto` returning `EPIPE`/`ENOTCONN`/`ECONNRESET` during concurrent `rcv_thread` `onReceived` or repeated error).
