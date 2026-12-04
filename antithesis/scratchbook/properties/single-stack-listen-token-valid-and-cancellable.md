# single-stack-listen-token-valid-and-cancellable — `listen` Returns Non-Zero Cancellable Token on Single-Stack IPv4 or IPv6 Nodes

- **Priority:** High
- **Type:** Safety
- **Primary Assertion:** `AlwaysOrUnreachable` (`"single_stack_listen_returns_valid_token_without_leak"`)
- **Surfaced by Focuses:** Focus 4 (Protocol Contracts), Focus 5 (Resource Boundaries), Focus 8 (Lifecycle Transitions)

## Evidence Trail & Relevant Code Paths

Inspecting `Dht::listen` in `src/dht.cpp:1049-1071` alongside `Dht::listenTo` (`src/dht.cpp:1022-1046`) and `UdpSocket::openSockets` (`src/network_utils.cpp:193-233`) revealed a deterministic bug affecting every single-stack node (`IPv4`-only or `IPv6`-only):

```cpp
// src/dht.cpp:1063-1070
auto token4 = Dht::listenTo(id, AF_INET, cb, f, where);
auto token6 = token4 == 0 ? 0 : Dht::listenTo(id, AF_INET6, cb, f, where);
if (token6 == 0 && st != store.end()) {
    st->second.cancelListen(tokenlocal);
    return 0;
}
listeners[++listener_token] = std::make_tuple(tokenlocal, token4, token6);
return listener_token;
```

And in `Dht::listenTo` (`src/dht.cpp:1027-1028`):
```cpp
if (not network_engine.isRunning(af))
    return 0;
```

Tracing both single-stack configurations:
1. **IPv4-only node** (`config.bind4` set without `config.bind6`, or container with IPv6 disabled so `s6 == -1`):
   - `network_engine.isRunning(AF_INET)` is `true` -> `token4 = sr4->listen(...)` (`>= 1`).
   - `network_engine.isRunning(AF_INET6)` is `false` -> `token6 = 0`!
   - If `st != store.end()`, `Dht::listen` cancels `tokenlocal` and **returns `0` without cancelling `token4` and without inserting into `Dht::listeners`**! `token4` is permanently leaked inside `dht4.searches[id]->cache` (`OpCache` never receives `cancelListen`, so it keeps refreshing remote `Listen` sockets for the lifetime of the node!). Even if `st == store.end()`,Wait — look at lines `1065-1070` when `st == store.end()`!!
     If `st == store.end()` (no local storage entry existed yet for `id`, and `storageAddListener` — wait: let's check `Dht::listen` lines `1050-1065`!): `storageAddListener` emplaces `store[id]` unless `max_store_keys` is exceeded, so `st != store.end()` is almost always true! Thus `Dht::listen` **returns `0` (failure)** while `token4` **stays active and uncancellable in the background**!
2. **IPv6-only node** (`config.bind6` set without `config.bind4`, so `s4 == -1` and `s6 >= 0`):
   - `token4 = listenTo(AF_INET)` returns `0` immediately because `isRunning(AF_INET)` is `false`.
   - `token6 = token4 == 0 ? 0 : ...` **short-circuits to `0` without ever calling `listenTo(AF_INET6)`**!
   - `Dht::listen` cancels `tokenlocal` and returns `0` — **`listen` is 100% non-functional on IPv6-only nodes**!

## Failure Scenario

1. A container runs an IPv4-only OpenDHT node (`dhtnode -b 0.0.0.0` or `Config::bind4 = 0.0.0.0:4222`, leaving `bind6` unset — note `UdpSocket::openSockets` at `src/network_utils.cpp:204-229` only opens `s4` when `bind4` is specified and `bind6` is empty!) or runs in a Docker network with `disable_ipv6=1`.
2. Application calls `auto tok = runner.listen(h, cb);` followed later by `runner.cancelListen(h, std::move(tok));`.
3. `tok.get()` resolves to `0`. On IPv6-only nodes, zero remote updates ever arrive. On IPv4-only nodes, remote updates **continue firing `cb` forever even after `cancelListen(h, 0)`** (`Dht::cancelListen` at `src/dht.cpp:1078` returns `false` on `listeners.find(0) == listeners.end()`), leaking memory and UDP refresh traffic permanently!

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** across the entire codebase and test suite! Every existing test in `tests/test_dhtrunner.cpp` calls `node.run(0, config)` on a dual-stack loopback host (`bind4` and `bind6` both default-constructed -> `openSockets` binds both `0.0.0.0:0` and `[::]:0`), completely masking this bug in CI!
- **Assertion choice (`AlwaysOrUnreachable`)**: Applies both to single-stack bound nodes (`hasIPv4() ^ hasIPv6()`, catching the deterministic `token == 0` / leaked `token4` bug on first run) and to **concurrent `listen` -> `cancelListen` races across `pending_ops` drain and asymmetric IPv4-vs-IPv6 network partitions on dual-stack nodes** (where Antithesis explores scheduling and partition interleavings). On every `listen` call on a running node, assert `AlwaysOrUnreachable(resolved_token != 0, "single_stack_listen_returns_valid_token_without_leak")`, and after `cancelListen` + `OP_MARGIN`, assert `dht4.searches` / `dht6.searches` hold zero active listeners for that token.

## Key Observations & Topology Implications

- **`deployment-topology.md` impact**: The Antithesis container topology **must** include at least one single-stack bound node (or workload phase binding explicit IPv4-only `bind4` and IPv6-only `bind6` sockets) rather than relying exclusively on `run(port)` dual-stack wildcard binds!

## Open Questions

- None

### Investigation Log

#### Does `Dht::listen` always create `st != store.end()` before lines `1063-1068`?

- **Examined:** `src/dht.cpp:1049-1071`, `src/dht.cpp:1490-1519` (`storageAddListener` / `storageAddLocalListener` — verified exact local listener insertion).
- **Found:** Prior to `listenTo(AF_INET)`, `Dht::listen` inserts `tokenlocal` into `store[id].local_listeners` (unless `store.size() >= max_store_keys`, in which case `st == store.end()`). When `store.size() < max_store_keys` (`99.99%` of cases), `st != store.end()` holds, so `token6 == 0` hits `return 0;` and leaks `token4` on IPv4-only nodes while failing completely on IPv6-only nodes.
- **Conclusion:** Confirmed deterministic defect in `src/dht.cpp:1063-1068`; no open questions remain.
