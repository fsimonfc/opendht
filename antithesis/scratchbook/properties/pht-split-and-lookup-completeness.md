# pht-split-and-lookup-completeness — Prefix Hash Table Lookups Remain Complete Across Concurrent Leaf Splits and Probabilistic Canary Updates

- **Priority:** Medium
- **Type:** Safety
- **Primary Assertion:** `AlwaysOrUnreachable` (`"pht_inserted_keys_remain_discoverable_across_splits"`) + `Reachable` (`"pht_leaf_split_executed"`)
- **Surfaced by Focuses:** Focus 1 (Data Integrity), Focus 7 (Distributed Coordination), Focus 11 (Wildcard)

## Evidence Trail & Relevant Code Paths

`dht::indexation::Pht` (`include/opendht/indexation/pht.h`, `src/indexation/pht.cpp`) builds a distributed trie over flat OpenDHT `InfoHash` keys so applications can perform multi-dimensional prefix and nearest-neighbor range queries. The Wildcard pass examined how `Pht`'s multi-key invariants interact with OpenDHT's non-transactional `put`/`get` and TTL expiration:

1. **Exponential Canary Decay Breaking Binary Search (`src/indexation/pht.cpp:312-332`, `155-235`)**:
   - `Pht::lookupStep` performs a binary search over prefix lengths `[lo, hi]` by querying `dht_->get(p.getPrefix(mid).hash())` for values with `user_type == canary_` (`"<name>.pht"`). **If any ancestor prefix `p[0..mid]` lacks a live canary, binary search sets `*hi = mid - 1` (`src/indexation/pht.cpp:208`) and never descends to the deeper leaf!**
   - Now look at `Pht::updateCanary(Prefix p)` (`src/indexation/pht.cpp:312-332`):
     ```cpp
     dht_->put(p.hash(), std::move(canary_value), [=](bool) {
         static std::bernoulli_distribution d(0.5);
         std::random_device rd;
         if (p.size_ and d(rd))
             updateCanary(p.getPrefix(-1));
     });
     ```
     - Every canary is stored as one-shot `ValueType::USER_DATA` (`expiration = 10 minutes`)!
     - Each level upward only refreshes with probability `0.5`! At trie depth `d` (e.g., `d = 12` after splits on clustered keys), a leaf insert refreshes the depth-`1` or root canary with probability $2^{-12} \approx 0.00024$! Once `10 minutes` pass without $2^d$ inserts hitting that branch, an upper internal node's canary **expires** while leaf entries (newly inserted) are still live — partitioning the trie and causing `lookup` to return empty or wrong leaves!
   - **Data race bonus (`line 318`)**: `static std::bernoulli_distribution d(0.5);` is a function-local `static` object shared without synchronization across all `DhtRunner` callback threads in the process!
2. **Decentralized Listener-Triggered Split Migration & Dangling `this` Hazard (`src/indexation/pht.cpp:508-551`)**:
   `Pht::split` (`lines 536-551`) does **not** migrate existing `vals` itself! Instead, it only publishes canaries from `loc` down to `insert.size_` (`updateCanary`) and inserts the single new `entry`, relying entirely on every *previous* writer's `Pht::checkPhtUpdate` (`lines 508-534`), which registered an untracked `dht_->listen(next_prefix.hash(), ...)` capturing raw `this` to re-insert its own `entry` (`done_cb = nullptr`) upon seeing a `canary_`!
   - If any prior writer disconnected, restarted, experienced listener unsync/loss, or ran on a single-stack socket where `Dht::listen` fails (`src/dht.cpp:1065`), its entries **never migrate** to the new child leaves while `lookupStep`'s binary search now descends past the parent node to empty children!
   - Worse, `Pht` never stores or cancels the `dht_->listen` tokens created in `checkPhtUpdate`: destroying a `Pht` object while its `DhtRunner` remains alive leaves live `listen` callbacks holding a dangling `this` pointer (`use-after-free` on next split)!

## Failure Scenario

1. Workload inserts `25` indexed keys (exceeding `MAX_NODE_ENTRY_COUNT = 16` to force multi-level `Pht::split`) into a `Pht` instance across the DHT cluster under transient packet loss and advances past `ValueType::USER_DATA` TTL (or custom PHT TTL if configurable; note `Pht` hardcodes `ValueType::USER_DATA` at `src/indexation/pht.cpp:341`).
2. Either a `split` migration `put` fails silently while child canaries succeed (stranding older keys at the parent prefix where `lookup` no longer stops!), or an ancestor canary expires while deeper leaf entries remain live.
3. Subsequent `pht.lookup(key)` after `ANTITHESIS_STOP_FAULTS` misses an inserted, unexpired key whose `insert` callback reported `ok == true`!

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** as an Antithesis assertion (`tests/test_pht.cpp` tests split on healthy in-memory loopback within `< 5s`, never exercising packet loss during `split` or canary expiration).
- **Workload-side instrumentation**:
  When `OPENDHT_INDEXATION=ON` (default `ON` in `CMakeLists.txt:49`), run a PHT workload inserting `> 20` keys from live `Pht` client instances to trigger `Pht::split` (`Reachable("pht_leaf_split_executed")`) under packet loss, recording every `(key_spec, target_value)` whose `insert` `done_cb(true)` succeeded. Only **after `ANTITHESIS_STOP_FAULTS` + a split-migration quiescence window (`>= 15s`) with the `Pht` writer instances still alive** (avoiding false positives during asynchronous `checkPhtUpdate` listener-driven migration) and while `now < insert_time + USER_DATA.expiration - margin`, run `pht.lookup(key_spec)` and assert `AlwaysOrUnreachable(found_expected_index_entry, "pht_inserted_keys_remain_discoverable_across_splits")`.

## Key Observations

- Because `Pht` hardcodes `ValueType::USER_DATA` (`10 minutes`, `src/indexation/pht.cpp:341`), testing the `split` non-atomicity failure requires only a 30-second run with packet loss, whereas testing the probabilistic ancestor canary expiration (`0.5^d`) requires a `> 10 minute` run where inserts continue at depth `>= 8` across the 10-minute boundary!

## Open Questions

- None

### Investigation Log

#### How does `Pht::split` migrate existing entries when a leaf exceeds `MAX_NODE_ENTRY_COUNT`?

- **Examined:** `src/indexation/pht.cpp:365-385, 508-551`, `include/opendht/indexation/pht.h`.
- **Found:** `Pht::split` (`lines 536-551`) never touches `vals` beyond computing `loc = findSplitLocation(full, vals)`. Instead, each prior writer's `checkPhtUpdate` (`lines 508-534`) sets up an untracked `dht_->listen` on `full.getPrefix(p.size_ + 1).hash()` to re-run `insert(..., check_split=false, done_cb=nullptr)` when a `canary_` appears. Any offline/restarted original writer fails to migrate its entry on split, and destroying `Pht` before `DhtRunner` leaves dangling `this` pointers in active `DhtRunner` listeners!
- **Conclusion:** Verified in `src/indexation/pht.cpp:508-551`; high-probability bug-finder under writer churn, packet loss, or `Pht` lifecycle teardown.
