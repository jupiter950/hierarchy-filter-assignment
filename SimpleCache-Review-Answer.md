## Code Review: `SimpleCache<K, V>`

The implementation uses `ConcurrentHashMap`, which provides thread-safe basic reads and writes, but several production-critical issues remain for a highly concurrent system.

### 1) Expired entries are never removed

The `get()` method checks TTL and returns `null` for expired values, but it does not delete expired entries from the map.

**Production impact:**  
Memory usage will continuously grow as writes accumulate. Under sustained traffic, this increases GC pressure, raises latency, and can eventually cause out-of-memory failures.

### 2) `size()` reports raw entries, not valid cache entries

`size()` returns `cache.size`, which includes expired entries that are no longer usable.

**Production impact:**  
Monitoring and capacity decisions become misleading. Operators may believe the cache is healthy/populated while much of it is stale data.

### 3) Hard-coded TTL (`ttlMs = 60000`)

TTL is fixed in code and cannot be configured per environment or use case.

**Production impact:**  
This prevents safe tuning in production. A TTL that is too short increases backend load and miss rate; too long increases stale-data risk.

### 4) Expiry based on wall-clock time (`System.currentTimeMillis()`)

Wall-clock time can jump due to NTP adjustments, host time drift, or manual clock changes.

**Production impact:**  
Entries may expire too early or too late unpredictably, causing inconsistent behavior and difficult-to-diagnose incidents.

### 5) No explicit invalidation or maintenance operations

There are no APIs such as `remove(key)`, `clear()`, or background cleanup.

**Production impact:**  
Known-stale data cannot be proactively evicted after source updates. Stale entries remain in memory and data freshness is harder to control.

### 6) No capacity bound or eviction policy

The cache is unbounded and has no policy (LRU/LFU/etc.) for controlling growth.

**Production impact:**  
High key-cardinality workloads can exhaust heap memory, especially when combined with non-evicted expired entries.

### 7) No protection against cache stampede

When a hot key expires or is missing, many concurrent threads can miss together and hit the backing service simultaneously.

**Production impact:**  
This can amplify load on downstream systems (DB/API), increase tail latency, and trigger cascading failures during spikes.

### 8) No observability (hits, misses, evictions, expirations)

The implementation exposes no metrics.

**Production impact:**  
It is difficult to tune TTL, verify effectiveness, or quickly diagnose regressions and production incidents.

## Summary

While the code is thread-safe at the map-operation level, it is not production-ready for a high-concurrency cache workload. The main blockers are unbounded memory growth, inaccurate cache accounting, non-robust expiration behavior, and missing operational controls/telemetry.
