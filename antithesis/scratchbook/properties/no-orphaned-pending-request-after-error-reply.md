# no-orphaned-pending-request-after-error-reply — Protocol Error Replies Never Leave Detached Pending Requests in Scheduler

- **Priority:** High
- **Type:** Safety
- **Primary Assertion:** `Unreachable` (`"network_engine_unhandled_error_detaches_pending_request"`)
- **Surfaced by Focuses:** Focus 3 (Failure Recovery), Focus 4 (Protocol Contracts)

## Evidence Trail & Relevant Code Paths

Look closely at the exact execution sequence in `NetworkEngine::process` when `MessageType::Error` arrives (`src/network_engine.cpp:642-696`):

1. At lines `658-662`:
   ```cpp
   req = node->getRequest(msg->tid);
   if (req)
       node->received(now, req);
   ```
   Inside `Node::received` (`src/node.cpp:86-93`), `if (req) requests_.erase(req->getTid());` **immediately removes `req->tid` from `node->requests_`**!
2. Next, at lines `678-695` (`case ParsedMessage::Type::Error:`):
   ```cpp
   if (req
       && ((msg->error_code == DhtProtocolException::NOT_FOUND
            && req->getType() == MessageType::Refresh)
           || (msg->error_code == DhtProtocolException::UNAUTHORIZED
               && (req->getType() == MessageType::AnnounceValue
                   || req->getType() == MessageType::Listen)))) {
       req->last_try = time_point::min();
       req->reply_time = time_point::min();
       if (not onError(req, DhtProtocolException {msg->error_code}))
           req->setExpired();
   } else {
       if (logger_)
           logger_->warn("[node {} {}] received unknown error message {}", ...);
   }
   ```
3. **The Orphaned Request Bug**:
   Whenever `req != nullptr` enters the `else` branch (which happens for **every valid `Error` code other than those three exact pairs** — including `Refresh` + `401 UNAUTHORIZED`, `GetValues`/`AnnounceValue`/`FindNode` + `400 BAD_REQUEST`, and `203 NON_AUTHORITATIVE_INFORMATION`):
   - `req->tid` has **already been erased** from `node->requests_` at line `662`!
   - Yet `req->state_` is **still `Request::State::PENDING`**, and `req->next_step` is **still scheduled** in `scheduler`!
   - When `NetworkEngine::requestStep(req)` next fires (`src/network_engine.cpp:376-412`), `req->pending()` is true, so it **retransmits the UDP packet on the wire using `req->tid`** (`send(node.getAddr(), ...)` does *not* re-insert `req` into `node->requests_` — only `Node::sendRequest` does that!).
   - Because `req->tid` is gone from `node->requests_`, **any subsequent `Reply` or `Error` from the peer to those retries fails `node->getRequest(msg->tid)` and is dropped**!
   - After 3 futile retries (`~22s`), `requestStep` hits `attempt_count >= MAX_ATTEMPT_COUNT` and calls **`node.setExpired()`** (`line 382`), killing the healthy `Node` and every unrelated request and listener socket open to it!

## Failure Scenario

1. **Fast Antithesis Trigger (~5–10s instead of 45m)**: Node `A` publishes a permanent value with `ValueType(100, expiration = 15s)` to `dht-node-2` (static IP/port, `persist_path` enabled). `dht-node-2` restarts cleanly (`DhtState` at `src/dht.cpp:2905` preserves `myid` and values, **but omits `secret`/`old_secret`**, immediately invalidating `A`'s cached write token!). Within `5s` (`15s - REANNOUNCE_MARGIN`), `A` sends `Refresh` (`tid = 55`) to `dht-node-2`.
2. `B` honestly replies `Error [401, "Incorrect token"]` (`tid = 55`).
3. `A` erases `tid = 55` from `B->requests_`, hits the `else` branch logging `"received unknown error message 401"`, keeps `req(55)` `PENDING` in `scheduler`, spams futile UDP retries for 22 seconds whose replies cannot even be matched, and then marks `B` `expired_`!

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** in both production code and `tests/`.
- **Assertion choice (`Unreachable`)**: In a cluster of non-Byzantine OpenDHT nodes, reaching the `else` branch at `src/network_engine.cpp:691` with a non-null matched `req != nullptr` means an OpenDHT peer emitted a protocol `Error` that the sender's state machine failed to handle, leaving a corrupted half-erased `PENDING` `Request`! Placing `UNREACHABLE("network_engine_unhandled_error_detaches_pending_request")` when `req != nullptr` in that `else` branch (or asserting `Always(!req->pending() || node->getRequest(req->getTid()) == req)` right after `process()` returns) pinpoints this state-machine corruption on the very first occurrence.

## Open Questions

- None

### Investigation Log

#### Does `NetworkEngine::requestStep` re-register `req->tid` in `node->requests_` when retrying?

- **Examined:** `src/network_engine.cpp:376-423` (`requestStep`, `sendRequest`), `src/node.cpp:74-95` (`sendRequest`, `received`).
- **Found:** `Node::sendRequest` (`src/node.cpp:74`) is ONLY called once in `NetworkEngine::sendRequest` (`src/network_engine.cpp:417`) when a request is initially created! Retries in `NetworkEngine::requestStep` (`line 395`) call `send(node.getAddr(), (const char*) req->parts[i].data(), ...)` directly without touching `node->requests_`. Therefore, once `node->received(now, req)` erases `req->tid` at line `662`, `req` is irreversibly orphaned if `req->cancel()` / `req->setDone()` / `req->setExpired()` is not called!
- **Conclusion:** Confirmed 100% deterministic state-machine bug; zero open questions remain.
