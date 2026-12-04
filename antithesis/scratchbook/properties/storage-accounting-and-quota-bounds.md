# storage-accounting-and-quota-bounds — Storage Byte/Count Totals Match Live Entries and Respect Quotas

- **Priority:** High
- **Type:** Safety
- **Primary Assertion:** `Always` (`"storage_accounting_matches_live_entries_and_quotas"`) + `Reachable` (`"remote_storage_quota_eviction_executed"`)
- **Surfaced by Focuses:** Focus 1 (Data Integrity), Focus 5 (Resource Boundaries)

## Evidence Trail & Relevant Code Paths

`Dht` maintains incremental counters `total_store_size` and `total_values` (`include/opendht/dht.h:348-349`), per-IP `StorageBucket` quotas in `store_quota` (`std::map<SockAddr, StorageBucket>`), and `local_store_quota` (`std::unique_ptr<StorageBucket>`), exposed publicly via `DhtRunner::getStoreSize()` (`include/opendht/dhtrunner.h:404`).

Multiple mutation paths update these counters via signed deltas (`Storage::StoreDiff` `{size_diff, values_diff, edited_values}`):
- `Dht::storageStore` (`src/dht.cpp:1468-1482`): adds `store.second.size_diff` and `values_diff`, then conditionally calls `expireStore()` if `total_store_size - local_store_quota->size() > max_store_size`.
- `Dht::storageRemoved` (`src/dht.cpp:1544-1546`): subtracts `totalSize` and `values.size()` using unsigned `size_t` arithmetic (underflow wraps to `SIZE_MAX` if any double-remove or size mutation occurs after insertion!).
- `Dht::maintainStorage` (`src/dht.cpp:2192-2194`): calls `auto diff = storage.second.clear(storage.first); total_store_size += diff.size_diff; total_values += diff.values_diff;`.
- `Storage::store` (`src/storage.h:183-250`): on value edit (`it != values.end()`), computes `ssize_t size_diff = value->size() - it->size()` and calls `it->store_bucket->erase(id, value->id, it->size())` before reassigning `it->store_bucket = store_bucket` (for instance, when a local put overwrites a remote value or vice versa!).
- `Dht::expireStore()` (`src/dht.cpp:1588-1630`): evicts from the largest `store_quota` IP bucket, with an infinite `while (true)` inner loop (`line 1605`) if `largest->second` ever contains a stale `(InfoHash, Value::Id)` reference whose `store.find(exp_value.first)` is missing or `storage->second.remove(...)` returns empty!

## Failure Scenario

1. Concurrent remote announces, edits changing payload sizes and/or `store_bucket` ownership (remote-to-local or IP-A-to-IP-B), `importValues`, `maintainStorage` `clear()`, and quota evictions interleave on a key.
2. Any mismatch between `Value::size()` at insertion time vs. removal time, or a stale entry in `StorageBucket`, either:
   - Underflows `total_store_size` (`total_store_size - local_store_quota->size()` wraps around `size_t`, triggering catastrophic eviction of all remote data in `expireStore()`),
   - Causes `expireStore()`'s inner `while (true)` (`src/dht.cpp:1605`) to spin forever on `dht_thread`, or
   - Allows remote or local bytes to exceed `max_store_size` / `max_local_store_size`.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** as an Antithesis assertion. `tests/test_storage.cpp` checks `storeSize <= REMOTE_LIMIT * 2` and `storeSize <= LOCAL_LIMIT` in simple 2-node tests, without checking exact accounting conservation or remote/local ownership transitions on edits.
- **SUT-side instrumentation (recommended)**:
  At the end of `Dht::expireStore()`, `Dht::storageStore()`, and `Dht::maintainStorage()`, assert `Always` (`"storage_accounting_matches_live_entries_and_quotas"`):
  1. `total_store_size == sum_{s in store} s.second.totalSize()`
  2. `total_values == sum_{s in store} s.second.valueCount()`
  3. `total_store_size == local_store_quota->size() + sum_{q in store_quota} q.second.size()`
  4. `max_local_store_size == STORAGE_LIMIT_UNLIMITED || local_store_quota->size() <= max_local_store_size`
  5. `total_store_size - local_store_quota->size() <= max_store_size` (immediately after `expireStore()`).
- **Workload-side instrumentation**:
  Configure small `max_store_size` (e.g., `16 KiB`), `max_local_store_size` (`16 KiB`), and `max_store_keys` (`64`), drive mixed local/remote `put` + size-changing signed edits + `exportValues`/`importValues`, and poll `node.getStoreSize()` asserting no `size_t` wraparound (`storeSize < (1ULL << 40)`) and `storeSize <= max_store_size + max_local_store_size`.

## Key Observations

- `Value::size()` (`src/value.cpp`) sums `cypher.size() + data.size() + signature.size() + user_type.size() + ...`. Because `Dht` stores `Sp<Value>`, any caller mutating a `Sp<Value>` in place *after* passing it to `DhtRunner::put` would corrupt `ValueStorage` size accounting (`Storage::store` caches `size_diff` from insertion time while `storageRemoved` subtracts `value->size()` at removal time!).

## Open Questions

- None

### Investigation Log

#### Can `StorageBucket::getOldest()` in `expireStore()` spin infinitely if `store.find(exp_value.first)` fails?

- **Examined:** `src/dht.cpp:1597-1623`, `src/storage.h:28-85, 183-280`.
- **Found:** In `src/dht.cpp:1605-1618`, `while (true)` calls `auto exp_value = largest->second.getOldest()` (which peeks `entries.begin()` **without** popping it!) and only breaks if `storage != store.end()` AND `storage->second.remove(...)` succeeds (which calls `store_bucket->erase(...)`). If a `StorageBucket` ever retains an orphan entry not present in `store`, `while (true)` is an uninterruptible infinite loop on `dht_thread`! Every `Storage::store`, `remove`, `expire`, and `clear` currently calls `store_bucket->erase`, so orphan entries should never exist — making exact bucket-vs-store conservation a high-value SUT invariant.
- **Conclusion:** Question resolved; conservation invariant directly guards against the infinite loop condition.
