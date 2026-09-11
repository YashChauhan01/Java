# Java `Map` & `HashMap` Internals

## 1. Why `Map` Is Not Part of the `Collection` Hierarchy

- `List`, `Set`, `Queue`, `Stack` etc. all extend `Collection` because their APIs operate on a **single stream of values** (add, remove, iterate over one value at a time).
- `Map` stores **key-value pairs**, not standalone values — its operations (lookup by key, insert by key, etc.) are fundamentally different, so the `Collection` method set doesn't apply.
- This is why `Map` is a **separate interface hierarchy**, not a child of `Collection`.
- Relevance to `Set`: `HashSet` is internally backed by a `HashMap`, `LinkedHashSet` by a `LinkedHashMap`, and `TreeSet` by a `TreeMap` — understanding `Map` internals is a prerequisite for understanding `Set` internals.

---

## 2. `Map` Interface — Core Properties

- `Map` is an **interface**; concrete implementations include `HashMap`, `Hashtable`, `LinkedHashMap`, `TreeMap`.
- Stores data as **key → value** pairs.
- **Keys must be unique** — inserting a duplicate key **overwrites** the existing value for that key.
- **Values may be duplicated** across different keys.

### Common Methods

| Method | Responsibility |
|---|---|
| `size()` | Returns the number of key-value mappings present. |
| `isEmpty()` | Returns `true` if the map has zero mappings. |
| `containsKey(k)` | Returns `true` if the given key exists in the map. |
| `get(k)` | Returns the value mapped to the given key. |
| `put(k, v)` | Inserts a new mapping, or **overwrites** the value if the key already exists. |
| `putIfAbsent(k, v)` | Inserts the mapping only if the key is **absent**, or if the key exists but its **current value is `null`**. Does nothing if the key already maps to a non-null value. |
| `remove(k)` | Removes the mapping for the given key and returns the removed value. |
| `keySet()` | Returns a `Set` view containing all keys. |
| `values()` | Returns a `Collection` view containing all values. |
| `entrySet()` | Returns a set-like view of all key-value mapping objects (`Map.Entry`), used for iteration. |
| `getOrDefault(k, default)` | Returns the value for the key if present, otherwise returns the supplied default value. |

---

## 3. Core Components (Internal Design)

| Component | Responsibility |
|---|---|
| `Map.Entry<K,V>` | A **sub-interface** nested inside `Map`. Represents a single key-value mapping abstraction. Cannot be implemented/accessed directly — accessed through the enclosing `Map` interface. |
| `Node<K,V>` (in `HashMap`) | `HashMap`'s concrete implementation of `Map.Entry`. Each node holds **four fields**: `hash`, `key`, `value`, `next` (a pointer to the next `Node` in the same bucket, forming a linked list on collision). |
| `table` (internal array) | The backing array of `Node<K,V>` buckets — this is where all entries are physically stored. Its length is the map's **capacity**. |
| **Load Factor** | A threshold ratio (default **0.75**) controlling when the internal table is resized (`capacity × loadFactor` = resize threshold). |
| **Rehashing** | The process of doubling the table's capacity and recomputing bucket indices for all existing entries when the threshold is crossed. |
| **Treeify threshold** | When a single bucket's linked list grows to a defined size (default **8**), `HashMap` converts that bucket's linked list into a **balanced binary search tree** (red-black tree) to bound worst-case lookup time. |

---

## 4. Internal Storage Structure

- `HashMap` stores data as **an array of `Node<K,V>`** (`table`), where each `Node` has: `hash`, `key`, `value`, `next`.
- **Default initial capacity**: `16` (indices `0`–`15`) when no size is specified in the constructor.
- A custom initial capacity can optionally be provided at construction time.

---

## 5. `put(key, value)` — Step-by-Step Execution Flow

1. **Compute hash**: `hashCode()` is invoked on the key to produce a hash value. The same key always produces the same hash on repeated calls (see the hashCode/equals contract in §7).
2. **Compute bucket index**: `index = hash % table.length` (conceptually — actual `HashMap` implementation uses bitwise operations, but the effect is index-within-capacity).
3. **Check the target bucket**:
   - **If empty** → a new `Node(hash, key, value, next=null)` is placed directly at that index.
   - **If occupied** (collision) → `HashMap` checks whether an existing node in that bucket has the **same key** (via `equals()`):
     - **Same key found** → the existing value is **overwritten**.
     - **No matching key** → a **new `Node`** is created and **appended** to the bucket's linked list (`next` pointer chains it to the existing node(s)), forming a linked-list-per-bucket structure — this is how **hash collisions** are resolved.
4. If the bucket's chain length reaches the **treeify threshold** (8), the linked list in that bucket is converted into a **balanced red-black tree** instead of continuing to grow as a linked list.
5. After every insertion, `HashMap` checks whether `size > capacity × loadFactor`. If so, it triggers **rehashing**: capacity doubles (16 → 32 → 64 → 128 …, always a power of two), and every existing entry is recomputed into a new bucket index in the enlarged table.

---

## 6. `get(key)` — Step-by-Step Execution Flow

1. **Compute hash** of the given key using the same `hashCode()` logic used during `put` — guaranteed to reproduce the same hash for an equal key.
2. **Compute bucket index** the same way as in `put` (`hash % table.length`).
3. **Traverse the bucket**: iterate the linked list (or tree) at that index, comparing each node's key against the target key using `equals()`.
4. On a match (**same hash AND `equals()` true**) → return that node's value.
5. If the bucket is a treeified (red-black tree) structure, the search proceeds in **O(log n)** by traversing the tree instead of a linear list scan.

---

## 7. The `hashCode()` / `equals()` Contract

Two mandatory rules govern how `HashMap` (and any hash-based collection) must behave:

1. **If two objects are equal (`equals()` returns `true`), their `hashCode()` values must also be equal.**
   - Guarantees that calling `hashCode()` repeatedly on an equal key always routes to the **same bucket index**, which is what makes `get`/`put` consistent.
2. **If two objects have the same `hashCode()`, they are not necessarily equal.**
   - Different keys **can** produce the same hash (a **hash collision**) — this is expected and handled via chaining/treeification, not a bug.
   - Consequently, `HashMap` lookups must **always** verify with `equals()` in addition to comparing hashes — never rely on hash equality alone to conclude object equality.

---

## 8. Collision Handling Summary

| Scenario | Mechanism |
|---|---|
| Two different keys hash to the same bucket index | A linked list is formed at that bucket via each `Node`'s `next` pointer (**chaining**). |
| A bucket's chain length exceeds the **treeify threshold (8)** | The chain is converted into a **balanced red-black tree** for that bucket. |
| Same key re-inserted (`put`) | Existing value is **overwritten**, not chained. |

---

## 9. Load Factor & Rehashing (Deep Dive)

- **Purpose**: prevents any single bucket's chain from growing excessively long, which would degrade lookup/insertion performance.
- **Default load factor**: `0.75`.
- **Resize threshold** = `current capacity × load factor`. Example: capacity `16` × `0.75` = `12` → once the **13th** key-value mapping is inserted, a **rehash** is triggered.
- **Rehash mechanics**:
  - Capacity **doubles** (always a power of two: 16 → 32 → 64 → 128 → …).
  - Every existing entry's bucket index is **recomputed** against the new (larger) capacity and redistributed.
- **Effect**: a larger table means more available buckets, which **statistically reduces collisions** and keeps chains short — preserving fast average-case performance as the map grows.
- Load factor alone doesn't **guarantee** low collisions — even with ample capacity, a pathological hash distribution could still cause many keys to collide into the same bucket. This is what the **treeify threshold** (§10) is designed to bound.

---

## 10. Treeification (Bound on Worst-Case Complexity)

- Even with sufficient table capacity, it's possible (worst case) that many keys hash into the **same bucket**, forming a long linked-list chain.
- **Treeify threshold**: default **8**. Once a bucket's chain length reaches this threshold, `HashMap` converts that bucket's linked list into a **balanced binary search tree** (implemented internally as a **red-black tree**, which self-balances, unlike a plain BST that could degrade to a skewed shape).
- A balanced BST guarantees **O(log n)** search within that bucket, instead of **O(n)** for a linear linked-list scan.
- Internally, `HashMap` tracks a **bin count** per bucket; once bin count crosses the treeify threshold, the bucket's structure is converted from list to tree.

---

## 11. Time Complexity

| Case | Complexity | Reason |
|---|---|---|
| **Average case** (get/put/remove) | **O(1)** | Hash function distributes keys evenly across buckets; each bucket holds ~0–1 entries. |
| **Worst case (if only chaining were used, no treeification)** | **O(n)** | All keys collide into one bucket → degenerates to a single linked list scan. |
| **Actual worst case (with treeification)** | **O(log n)** | Once a bucket's chain exceeds the treeify threshold (8), it converts to a balanced red-black tree, bounding worst-case lookup to logarithmic time. |

> **Interview-ready summary**: `HashMap` offers amortized **O(1)** average performance. Its true worst case is **O(log n)**, not **O(n)** — because any bucket whose chain grows past the treeify threshold (8) is automatically converted from a linked list into a balanced red-black tree.

---

## 12. Null Keys and Values

- `HashMap` **permits**:
  - **One `null` key** (stored at a computed bucket, same as any other key).
  - **Multiple `null` values** (values have no uniqueness constraint).
- Example semantics demonstrated:
  - `put(null, "test")` — inserts with `null` as the key.
  - `putIfAbsent(null, "zero")` — since key `null` already maps to a **non-null** value (`"test"`), the call does **nothing** (value stays `"test"`).
  - `putIfAbsent(0, "zero")` — since key `0` currently maps to `null`, the "absent" condition (empty **or** null-valued) is satisfied, so the value **is** overwritten to `"zero"`.

---

## 13. Iterating a `HashMap`

```java
for (Map.Entry<Integer, String> entry : map.entrySet()) {
    Integer key = entry.getKey();
    String value = entry.getValue();
    // process key/value
}
```
- `entrySet()` returns a set-like view of the internal `Node<K,V>` objects; each supports `getKey()` and `getValue()`.
- `keySet()` returns a `Set` view of just the keys, for iterating over keys alone.
- `values()` returns a `Collection` view of just the values, for iterating over values alone.

---

## 14. `HashMap` vs `Hashtable` vs `ConcurrentHashMap`

| | `HashMap` | `Hashtable` | `ConcurrentHashMap` |
|---|---|---|---|
| Thread safety | **Not** thread-safe | Thread-safe (synchronized) | Thread-safe |
| Null key allowed | Yes (one) | **No** | No |
| Null value allowed | Yes (multiple) | **No** | No |
| Ordering guarantee | No defined order | No defined order | No defined order |
| Structural difference from `HashMap` | — | Otherwise functionally identical to `HashMap` | Uses finer-grained locking internally for concurrency |

- `Hashtable` is essentially a **synchronized version of `HashMap`** — the only material differences are thread-safety and the null key/value restriction.
- `HashMap` has two thread-safe variants: **`Hashtable`** and **`ConcurrentHashMap`**.

---

## 15. Pitfalls & Best Practices

| Pitfall / Misconception | Correct Understanding |
|---|---|
| Assuming equal hash codes imply equal objects | **False** — hash collisions are expected; always rely on `equals()` for actual comparison, never hash equality alone. |
| Assuming `HashMap` worst-case complexity is **O(n)** | Only true if treeification didn't exist. In modern `HashMap`, once a bucket's chain exceeds the treeify threshold (8), it becomes a red-black tree, bounding worst case to **O(log n)**. |
| Overriding `equals()` without overriding `hashCode()` (or vice versa) | Breaks the `hashCode`/`equals` contract — two "equal" objects could land in different buckets, silently breaking `get`/`containsKey`/`put` overwrite behavior. **Always override both together.** |
| Assuming `HashMap` maintains insertion order | It does **not** — use `LinkedHashMap` if insertion order needs to be preserved. |
| Confusing `put()` and `putIfAbsent()` | `put()` **always overwrites** an existing key's value. `putIfAbsent()` only writes when the key is missing **or** currently mapped to `null`. |
| Assuming `Hashtable`/`ConcurrentHashMap` behave identically to `HashMap` around nulls | Both **reject** `null` keys and `null` values, unlike `HashMap`. |
| Using `HashMap` in multithreaded code without synchronization | `HashMap` is **not thread-safe** — use `ConcurrentHashMap` (preferred, finer-grained locking) or a synchronized wrapper/`Hashtable` for concurrent access. |

---

## 16. Quick Reference

```java
// Declaration with default capacity (16) and default load factor (0.75)
Map<Integer, String> map = new HashMap<>();

// Core operations
map.put(1, "SJ");                 // insert or overwrite
map.get(1);                       // fetch value by key
map.containsKey(2);                // existence check
map.putIfAbsent(3, "PJ");          // insert only if key missing or currently null
map.remove(1);                     // delete mapping, returns removed value
map.getOrDefault(9, "default");    // fallback if key absent
map.size();
map.isEmpty();

// Iteration
for (Map.Entry<Integer, String> e : map.entrySet()) { ... }
for (Integer k : map.keySet()) { ... }
for (String v : map.values()) { ... }
```

**Key internal facts to retain for interviews:**
- Backing structure: array of `Node<K,V>` (`hash`, `key`, `value`, `next`).
- Default capacity `16`, default load factor `0.75`, resize threshold = `capacity × loadFactor`.
- Resize doubles capacity and rehashes all entries.
- Collision → chaining (linked list) → treeified into a red-black tree once a bucket's chain hits **8** entries.
- Average time complexity: **O(1)**. True worst case: **O(log n)** (not O(n), due to treeification).
