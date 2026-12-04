# where-select-query-and-multiplex-isolation — `Where`/`Select` Query Accuracy & Multi-Query Multiplexing Isolation

- **Priority:** High (`P1`)
- **Type:** Safety + Liveness
- **Primary Assertion:** `Always` (`"where_select_query_matches_exact_predicate"`) + `Sometimes` (`"narrow_get_completes_alongside_broad_query"`)
- **Surfaced by Focuses:** Evaluation Gap G1 (Coverage Balance Lens — `Where`/`Select` query language & `SearchCache`/`SearchNode` multiplexing)

## Evidence Trail & Relevant Code Paths

OpenDHT embeds a SQL-like query engine (`Where` predicates over `id`, `ValueType`, `seq`, `owner`, `recipient`, `user_type`; `Select` field projections) in `include/opendht/value.h:470-620` and `src/value.cpp:540-670`, integrated into both `SearchCache` (`src/op_cache.h:168-205`, `src/op_cache.cpp:146-210`) and `Search` / `SearchNode` (`src/search.h:190-290`, `src/dht.cpp:757-781, 976-1015, 2678-2737`).

Targeted source verification uncovered three concrete defects in query satisfaction and concurrent multi-query multiplexing:

1. **`Select::isSatisfiedBy` Broken Against `SELECT *` (`src/value.cpp:576-580`)**:
   ```cpp
   bool Select::isSatisfiedBy(const Select& os) const {
       /* empty, means all values are selected. */
       return fieldSelection_.empty() ? os.fieldSelection_.empty() : subset(fieldSelection_, os.fieldSelection_);
   }
   ```
   An empty `fieldSelection_` means **`SELECT *` (all fields selected)**. When an existing cached query `os` has `os.fieldSelection_.empty() == true` (`SELECT *`) and a narrower query `this` requests specific fields (e.g., `SELECT (id, seq)`, `!fieldSelection_.empty()`), `subset(fieldSelection_, os.fieldSelection_)` evaluates `subset(non_empty, {})` -> **`false`**! Thus `Query::isSatisfiedBy` (`src/value.cpp:591`) fails to recognize that an active `SELECT *` `OpCache` or `Get` satisfies a projected query.
2. **`SearchNode::canGet` vs. `SearchNode::isDone` Pointer-Lookup Stall (`src/search.h:197-203, 255-258`, `src/dht.cpp:760-774`)**:
   - When `Get A` (`Where{}`) is in-flight (`sn->getStatus[q_A]` pending) on key `K` and a narrower `Get B` (`Where().id(42)`) starts concurrently on the same `DhtRunner` and key `K`, `SearchNode::canGet` (`src/search.h:197`) sees `get.isSatisfiedBy(*q_A) == true` (`pending_sq_status = true`) and **skips sending `GetValues` for `q_B`** (`sn->getStatus[q_B]` is never inserted).
   - When `Get A`'s reply arrives in `Dht::searchStep` (`src/dht.cpp:761-774`), `sr->isDone(Get A)` returns `true` and **erases `sn->getStatus[q_A]`** at line `772`, whereas `sr->isDone(Get B)` calls `sn->isDone(Get B)` (`src/search.h:256`), which performs an **exact `Sp<Query>` pointer lookup** `getStatus.find(q_B)` -> `end()` -> **`false`**! `Get B` fails to complete alongside `Get A` and either triggers a redundant second network round-trip on a later step or stalls if a slow/partitioned node holds `q_A` pending.
3. **Pointer-Keyed `SearchCache::OpMap` (`src/op_cache.h:198`, `src/op_cache.cpp:148-156`)**:
   `using OpMap = std::map<Sp<Query>, std::unique_ptr<OpCache>>;` keys `ops` by raw `shared_ptr<Query>` address (`ops.find(q)` only matches identical pointer instances), making query reuse depend entirely on registration order (`Where{}` registered before `Where().id(42)` shares 1 `OpCache`; `Where().id(42)` registered before `Where{}` spawns 2 separate `OpCache`s and 2 remote `Listen` sockets on the same `Search`).

## Failure Scenario

1. Writer puts multiple values `(vid=1..8)` with distinct `ValueType`, `user_type`, and `seq` under key `K`.
2. Reader node issues overlapping `listen(K, Where{})`, `listen(K, Where().id(3))`, `get(K, Where().id(3))`, and projected `Query(Select().field(Field::Id).field(Field::SeqNum), Where().id(3))` under packet reordering, then cancels one listener token while keeping the sibling listener alive.
3. Either a listener/getter receives values violating its `Where` predicate, misses matching updates after sibling `cancelListen`, fails to reuse `SELECT *` for projected `Select`, or `Get B` stalls behind a pending `Get A`.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: Partial happy-path unit tests exist in `tests/dhtrunner_tester.cpp` (`testListen` / `Where`), **missing** concurrent multi-query `canGet`/`isDone` interleavings, `Select::isSatisfiedBy` against `SELECT *`, and sibling `cancelListen` under packet loss.
- **Workload-side & SUT-side assertions**:
  - `Always(matches_where_and_select_schema, "where_select_query_matches_exact_predicate")`: Every value delivered to a `get` or `listen` callback with `Where`/`Select` satisfies `where.getFilter()(v)` and populates all selected fields, and cancelling token `T_1` never suppresses updates to sibling token `T_2` on the same key.
  - `Sometimes(narrow_get_completed_without_stall, "narrow_get_completes_alongside_broad_query")`: Concurrent overlapping `get(K, Where{})` and `get(K, Where().id(x))` both invoke their `DoneCallback` with matching results.

## Open Questions

- None

### Investigation Log

#### Does `Dht::listen` or `OpCache` leak empty vectors when sibling `Where` filters share one `OpCache`?

- **Examined:** `src/op_cache.cpp:117-138`, `src/op_cache.h:42-50`, `src/dht.cpp:986-1007`.
- **Found:** Although `OpCache::onValuesAdded` (`src/op_cache.cpp:124`) calls `l.get_cb(l.filter.filter(vals), false)` even when `filter` returns `{}` and ignores the `bool` return value directly, `Dht::listen` (`src/dht.cpp:987`) wraps every user callback in `OpValueCache::cacheCallback` (`src/op_cache.h:42-50`), which suppresses empty vectors inside `OpValueCache::onValuesAdded` and invokes `cancelListen` when the user callback returns `false`. By contrast, `Select::isSatisfiedBy` (`src/value.cpp:579`) and `SearchNode::canGet` vs. `isDone` (`src/search.h:197-203, 255-258`) are unmitigated defects.
- **Conclusion:** Focused the property on `Where`/`Select` predicate & projection accuracy, sibling `cancelListen` isolation, and concurrent `canGet`/`isDone` completion.
