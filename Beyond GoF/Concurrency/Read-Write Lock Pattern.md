# Read-Write Lock Pattern

> This pattern is a concurrency pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Allow multiple readers to access a shared resource concurrently while giving writers exclusive access.

## Problem

With a simple mutual exclusion lock, only one thread can access a shared resource at a time, even when all threads are only reading. If reads dominate writes, this unnecessarily limits throughput.

A read-write lock maintains two locks:

- A **read lock** shared by multiple readers (when no writer is active).
- A **write lock** held exclusively by one writer (when no readers or other writers are active).

## When to Use

- When a shared resource is read frequently and written infrequently.
- When readers do not modify the resource.
- When concurrent read throughput matters.
- When write operations must be atomic and exclusive.

## When Not to Use

- When the workload is mostly writes; the extra lock complexity may not help.
- When reads are very short and a simple lock is adequate.
- When lock fairness and writer starvation need careful handling; evaluate alternatives.

## Pros

1. Increases read concurrency.
2. Maintains write safety through exclusive access.
3. Suitable for caches, configuration maps, and in-memory indexes.

## Cons

1. More complex than a simple mutex.
2. Writers can starve in non-fair implementations.
3. Lock upgrade/downgrade can cause subtle bugs; Java's `ReentrantReadWriteLock` does not support upgrading a read lock to a write lock directly.
4. Overhead may not be worth it for very short critical sections.

## Structure

```mermaid
classDiagram
    class Cache {
        -Map data
        -ReadWriteLock lock
        +get(String key) String
        +put(String key, String value) void
    }
    class ReadWriteLock {
        <<interface>>
        +readLock() Lock
        +writeLock() Lock
    }
    class ReentrantReadWriteLock {
        +readLock() Lock
        +writeLock() Lock
    }
    class Reader
    class Writer
    Cache --> ReadWriteLock
    ReadWriteLock <|.. ReentrantReadWriteLock
    Reader --> Cache : reads
    Writer --> Cache : writes
```

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Reading : reader acquires read lock
    Reading --> Reading : another reader acquires read lock
    Reading --> Idle : last reader releases
    Idle --> Writing : writer acquires write lock
    Writing --> Idle : writer releases
    Reading --> Writing : writers wait for readers
    Writing --> Reading : readers wait for writer
```

```mermaid
sequenceDiagram
    participant Reader1
    participant Reader2
    participant Writer
    participant Lock as ReadWriteLock
    participant Cache
    Reader1->>Lock: readLock().lock()
    Reader2->>Lock: readLock().lock()
    Reader1->>Cache: get("user:1")
    Reader2->>Cache: get("user:1")
    Writer->>Lock: writeLock().lock()
    Note over Writer,Lock: Waits until readers release
    Reader1->>Lock: readLock().unlock()
    Reader2->>Lock: readLock().unlock()
    Lock-->>Writer: write lock acquired
    Writer->>Cache: put("user:1", "Alicia")
    Writer->>Lock: writeLock().unlock()
```

## Code Example (Java)

```java
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;

public class Cache {
    private final Map<String, String> data = new HashMap<>();
    private final ReadWriteLock lock = new ReentrantReadWriteLock();

    public String get(String key) {
        lock.readLock().lock();
        try {
            return data.get(key);
        } finally {
            lock.readLock().unlock();
        }
    }

    public void put(String key, String value) {
        lock.writeLock().lock();
        try {
            data.put(key, value);
        } finally {
            lock.writeLock().unlock();
        }
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Cache cache = new Cache();
        cache.put("user:1", "Alice");

        Thread reader1 = new Thread(() -> System.out.println("Reader 1: " + cache.get("user:1")));
        Thread reader2 = new Thread(() -> System.out.println("Reader 2: " + cache.get("user:1")));
        Thread writer = new Thread(() -> cache.put("user:1", "Alicia"));

        reader1.start();
        reader2.start();
        writer.start();

        reader1.join();
        reader2.join();
        writer.join();
    }
}
```

## Practical Guidance

- Always release locks in `finally` blocks.
- Avoid holding a read lock while calling external code that might acquire a write lock; this can cause deadlocks.
- For optimistic reads, consider `StampedLock` or immutable snapshots.
- Measure before optimizing; a simple lock is often good enough.

## Related Patterns

- **Monitor Object** uses a single mutual exclusion lock with condition variables.
- **Guarded Suspension** waits for a condition while holding a lock.
- **Thread Pool** and **Producer-Consumer** rely on concurrency primitives that may use read-write locks internally.
- **Optimistic Locking** avoids locks by detecting conflicts at write time.
