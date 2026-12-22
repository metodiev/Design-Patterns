# Cache-Aside Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Load data on demand into a cache from a data store and keep them consistent, reducing repeated access to the backing store.

## Problem

Applications often read the same data repeatedly. Querying the database or remote service on every request increases latency, load, and cost. A cache serves repeated reads faster, but the cache and store must stay coherent.

## When to Use

- When reads greatly outnumber writes.
- When data is read frequently and changes relatively infrequently.
- When the cache and data store can be kept consistent enough.
- When latency or database load must be reduced.

## When Not to Use

- When data changes constantly and strong consistency is required.
- When the working set is too large to fit in cache.
- When caching would expose stale or sensitive data.
- When the added complexity outweighs the read savings.

## Pros

1. Reduces latency for repeated reads.
2. Lowers load and cost on the backing data store.
3. Cache only contains data that is actually requested.
4. Simple to implement and fits read-heavy workloads.

## Cons

1. Cache misses add latency and extra round trips.
2. Data can become stale between cache and store.
3. Cache invalidation and consistency are hard.
4. The first request after eviction is slower.

## Structure

```mermaid
flowchart TD
    A["Application requests data"] --> B{"Present in cache?"}
    B -->|"Yes: cache hit"| C["Return cached data"]
    B -->|"No: cache miss"| D["Read from data store"]
    D --> E["Store data in cache with TTL"]
    E --> F["Return data"]
    C --> G["Done"]
    F --> G
```

```mermaid
sequenceDiagram
    participant App as Application
    participant Cache
    participant Store as DataStore
    App->>Cache: get(key)
    alt cache hit
        Cache-->>App: value
    else cache miss
        Cache-->>App: null
        App->>Store: read(key)
        Store-->>App: value
        App->>Cache: put(key, value, ttl)
    end
```

## Example (Java)

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

public class CacheAsideRepository {
    private final Map<String, String> cache = new HashMap<>();
    private final Map<String, String> store = new HashMap<>();

    public Optional<String> get(String key) {
        if (cache.containsKey(key)) {
            System.out.println("cache hit: " + key);
            return Optional.of(cache.get(key));
        }

        System.out.println("cache miss: " + key);
        String value = store.get(key);
        if (value != null) {
            cache.put(key, value);
        }
        return Optional.ofNullable(value);
    }

    public void update(String key, String value) {
        store.put(key, value);
        cache.remove(key);
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        CacheAsideRepository repo = new CacheAsideRepository();
        repo.update("user:1", "Alice");

        System.out.println(repo.get("user:1"));
        System.out.println(repo.get("user:1"));
    }
}
```

On writes, update the data store first and then invalidate or update the cache. Use time-to-live values to bound staleness. For high concurrency, consider write-through or write-behind variants.

## Related Patterns

- **Write-Through** updates the cache and store together on writes.
- **Write-Behind** writes to the cache and asynchronously flushes to the store.
- **Repository** can encapsulate cache-aside logic behind a data access interface.
- **Proxy** can wrap data access with caching behavior.
- **Fallback** can serve cached data when the primary store fails.
- **Circuit Breaker** can protect the data store during outages.
