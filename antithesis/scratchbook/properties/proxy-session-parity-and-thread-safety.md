# proxy-session-parity-and-thread-safety — HTTP Proxy Operations Preserve Listen/Put Lifecycle Parity Without Connection or Search Races

- **Priority:** High (`P1` — promoted during evaluation as `dht-proxy` is 1 of 5 SUT containers and a top-3 git bug-fix hotspot; `ExecutionContext` teardown concurrency factored into `runner-callback-reentrancy-and-execution-context-safety`)
- **Type:** Safety
- **Primary Assertion:** `AlwaysOrUnreachable` (`"proxy_client_server_ops_consistent_and_leak_free"`)
- **Surfaced by Focuses:** Focus 2 (Concurrency), Focus 4 (Protocol Contracts), Focus 10 (Version Compatibility), Focus 11 (Wildcard)

## Evidence Trail & Relevant Code Paths

When OpenDHT is built with `OPENDHT_PROXY_SERVER=ON` and `OPENDHT_PROXY_CLIENT=ON` (as in `docker/DockerfileNoble`), clients can operate over HTTP/REST (`DhtProxyClient` <-> `DhtProxyServer`) and dynamically toggle proxy mode via `DhtRunner::enableProxy(bool)` (`src/dhtrunner.cpp:995-1025`).

Source inspection across `src/dht_proxy_server.cpp`, `src/dht_proxy_client.cpp`, and `src/http.cpp` surfaced four high-impact bugs:

1. **Listener Token Leak on HTTP Keep-Alive Connection Reuse (`src/dht_proxy_server.cpp:855-868`)**:
   ```cpp
   auto& session = listeners_[request->connection_id()];
   session.hash = infoHash;
   session.response = response;
   session.token = dht_->listen(infoHash, ...);
   ```
   `listeners_` is a `std::map<restinio::connection_id_t, ListenerSession>` keyed solely by TCP `connection_id()`. If an HTTP/1.1 client sends a second `LISTEN` request on the same keep-alive connection (or reuses a connection ID after finishing a previous request without closing TCP), `session.hash` and `session.token` are **overwritten without calling `dht_->cancelListen` on the previous `session.token`** — leaking an active `DhtRunner::listen` forever!
2. **Unlocked Data Race on `DhtProxyClient::searches_` (`src/dht_proxy_client.cpp:590-632 vs 935, 974, 993`)**:
   `DhtProxyClient::getPut(key)`, `getPut(key, id)`, and `cancelPut(key, id)` read and mutate (`puts.erase(id)`) `searches_` (`std::map<InfoHash, ProxySearch>`) **without acquiring `searchLock_`**, racing directly with `httpClientThread_` callbacks (`handleResubscribe`, `handleExpireListener`, `doPut` timers) mutating `searches_` and `puts` under `std::lock_guard lock(searchLock_)`!
3. **Wall-Clock Jump Sensitivity via `asio::system_timer` (`src/dht_proxy_server.cpp:956, 974`, `src/dht_proxy_client.cpp:544, 902, 1384`)**:
   Both `DhtProxyServer` and `DhtProxyClient` schedule permanent-put refreshes and push-subscription expirations on **`asio::system_timer`** (`std::chrono::system_clock`) instead of `steady_timer`. Any forward wall-clock jump (NTP step or Antithesis clock jitter) immediately fires `handleCancelPushListen` / `handleCancelPermamentPut`, dropping active subscriptions and permanent puts prematurely!
4. **Synchronous Nested `io_context` Inside TLS OCSP Callback (`src/http.cpp:544-573`)**:
   When TLS with `checkOcsp_` is enabled, `Connection::set_ssl_verification` spins up a synchronous blocking HTTP OCSP query on a nested `asio::io_context` *inside* the OpenSSL handshake callback on the `io_context` thread, stalling all concurrent HTTP connections on that thread if the OCSP responder is slow or unreachable!

## Failure Scenario

1. Proxy clients issue concurrent `put(..., permanent=true)`, `cancelPut`, `listen` (including multiple `LISTEN` streams over HTTP/1.1 keep-alive), and push `SUBSCRIBE`/`RESUBSCRIBE` through `DhtProxyServer` while Antithesis injects TCP drops, delays, and wall-clock jitter.
2. Either `DhtProxyClient::cancelPut` triggers UB/segfault racing with `httpClientThread_` on `searches_`, `DhtProxyServer` leaks uncanceled `dht_->listen` tokens after all HTTP clients disconnect (`listeners_.empty()` yet `nodeProxy->getSearchesLog()` still holds active local listeners!), or wall-clock jitter kills active permanent puts.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** as an Antithesis assertion (`tests/test_dhtproxy.cpp` and `test_dhtproxy_stress.cpp` do not run `cancelPut` concurrently with listener expiry, reuse single TCP connection IDs for multiple `LISTEN`s, or inject wall-clock jumps).
- **Workload-side & SUT-side instrumentation**:
  - Run proxy client/server nodes with `OPENDHT_SANITIZE=ON` (ASan/UBSan catches `searches_` heap use-after-free on concurrent `cancelPut`).
  - After all proxy clients cancel/disconnect and `> OP_MARGIN` (`65s`) elapses under `ANTITHESIS_STOP_FAULTS`, query `/node/stats` and `nodeProxy` listener counts and assert `AlwaysOrUnreachable(active_proxy_listeners == 0 && proxy_put_values_match_native_dht, "proxy_client_server_ops_consistent_and_leak_free")`.

## Open Questions

- None

### Investigation Log

#### When does `DhtProxyServer` clean up `listeners_[connection_id]`?

- **Examined:** `src/dht_proxy_server.cpp:315-365, 535-565, 840-870`.
- **Found:** `DhtProxyServer` hooks RESTinio's `state_listener` (`on_state_changed`, `src/dht_proxy_server.cpp`) to erase `listeners_[conn_id]` and call `dht_->cancelListen(session.hash, session.token)` **only when the TCP connection transitions to `closed`**! Because `LISTEN` uses chunked streaming (`ResponseByParts`), normal clients keep one `LISTEN` per TCP connection until close — *unless* HTTP pipelining sends two `LISTEN` requests on one socket before close, in which case the first `session.token` is overwritten at line `860` and leaked permanently!
- **Conclusion:** Confirmed exact leak trigger (`2x HTTP LISTEN` on one TCP socket -> TCP close only cancels the second `session.token`).
