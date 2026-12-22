# Identity Map Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Ensure that each object loaded from the database is loaded only once, and that all code refers to the same in-memory instance for a given database identity.

## Problem

Running several queries can create multiple in-memory objects that represent the same row. A change made to one instance is then invisible to another, causing inconsistent behavior and lost updates. An Identity Map keeps a lookup by identity and returns the existing instance when the row has already been loaded.

## When to Use

- When the same entity is likely to be loaded more than once in a unit of work.
- When object identity must be consistent across related queries.
- When caching loaded entities improves performance.
- When combined with Unit of Work and Data Mapper.

## When Not to Use

- When objects are loaded once and discarded immediately.
- When the identity map would grow unbounded in a long-lived context.
- When the application is stateless per request and has no repeated identity loads.
- When simple read-only queries do not care about object identity.

## Pros

1. Guarantees a single instance per database identity.
2. Reduces duplicate database queries and memory use.
3. Supports change tracking and Unit of Work.
4. Prevents conflicting updates from separate copies.

## Cons

1. Must be scoped carefully to avoid stale data and memory leaks.
2. Adds synchronization concerns in concurrent contexts.
3. Needs invalidation when rows change outside the map.
4. Can hide bugs that would otherwise reveal identity mistakes.

## Structure

```mermaid
classDiagram
    class IdentityMap {
        -Map map
        +get(long key) Object
        +put(long key, Object value) void
        +remove(long key) void
        +clear() void
    }
    class User {
        -long id
        -String email
    }
    class UserMapper {
        -IdentityMap identityMap
        -Database database
        +findById(long id) Optional
    }
    UserMapper --> IdentityMap : caches
    IdentityMap --> User : stores
    UserMapper --> User : creates
```

```mermaid
sequenceDiagram
    participant Service
    participant Mapper as UserMapper
    participant Map as IdentityMap
    participant DB as Database
    Service->>Mapper: findById(7)
    Mapper->>Map: get(7)
    Map-->>Mapper: cached User or null
    alt already cached
        Mapper-->>Service: cached User
    else not cached
        Mapper->>DB: SELECT id, email FROM users WHERE id = 7
        DB-->>Mapper: row
        Mapper->>Mapper: new User(7, email)
        Mapper->>Map: put(7, user)
        Map-->>Mapper: stored
        Mapper-->>Service: User
    end
```

## Code Example (Java)

### Identity Map

```java
import java.util.HashMap;
import java.util.Map;

public class IdentityMap<K, V> {
    private final Map<K, V> map = new HashMap<>();

    public V get(K key) {
        return map.get(key);
    }

    public void put(K key, V value) {
        map.put(key, value);
    }

    public void remove(K key) {
        map.remove(key);
    }

    public void clear() {
        map.clear();
    }
}
```

### Mapper Using the Identity Map

```java
import java.util.Optional;

public interface UserDatabase {
    User loadUser(long id);
}

public class UserMapper {
    private final IdentityMap<Long, User> identityMap = new IdentityMap<>();
    private final UserDatabase database;

    public UserMapper(UserDatabase database) {
        this.database = database;
    }

    public Optional<User> findById(long id) {
        User cached = identityMap.get(id);
        if (cached != null) {
            return Optional.of(cached);
        }
        User loaded = database.loadUser(id);
        if (loaded == null) {
            return Optional.empty();
        }
        identityMap.put(id, loaded);
        return Optional.of(loaded);
    }
}
```

## Related Patterns

- **Unit of Work** relies on an Identity Map to return the same instance for change tracking.
- **Data Mapper** typically owns or uses the Identity Map during loading.
- **Repository** can expose identity-consistent access to aggregates.
- **Lazy Load** interacts with the map when resolving references.
- **Session** defines the lifetime and scope for the map.
