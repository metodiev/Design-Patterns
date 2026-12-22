# Distributed Lock Pattern

> This pattern is a distributed coordination pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Coordinate access to a shared resource so that at most one node executes a critical section at a time, using a lock stored in a shared system with expiry and ownership checks.

## Problem

In a single process, locks such as `synchronized` prevent concurrent access, but across multiple instances these locks are invisible to each other. A shared resource, such as a scheduled job, a ledger row, or a rate-limited API, may still require mutual exclusion. Nodes can crash while holding a lock, so the lock needs a lease timeout, and ownership must be verified so a slow node cannot release another node's lock.

## When to Use

- When multiple instances access a shared resource that is not concurrency-safe.
- When a scheduled job must run on only one instance at a time.
- When an external side effect or limited resource must be serialized.
- When correctness requires coordination and a time-limited lease is acceptable.

## When Not to Use

- When database transactions or unique constraints already solve the problem.
- When work can be partitioned so each item has a single owner.
- When an outage of the lock store would halt the system and is unacceptable.

## Pros

1. Provides mutual exclusion across processes and machines.
2. Enables coordination of singleton tasks and shared resources.
3. Expiry prevents crashed nodes from holding locks forever.
4. Can be built on familiar stores such as Redis, a database, or ZooKeeper.

## Cons

1. Expiry is unsafe if the owner pauses beyond the TTL, for example during GC.
2. Adds a dependency, latency, and failure modes to the critical path.
3. Network partitions complicate safety and liveness guarantees.
4. Reentrancy and atomicity depend on the capabilities of the backing store.

## Structure

```mermaid
classDiagram
    class DistributedLock {
        <<interface>>
        +acquire(String key, Duration ttl) LockHandle
        +renew(LockHandle handle, Duration ttl) boolean
        +release(LockHandle handle) boolean
    }
    class LockHandle {
        +String key
        +String ownerId
        +long fencingToken
    }
    class RedisClient {
        +setIfAbsent(String key, String value, Duration ttl) boolean
    }
    class RedisDistributedLock {
        -RedisClient client
    }
    class FencedResource {
        -long lastAcceptedToken
        +apply(LockHandle handle) void
    }
    DistributedLock <|.. RedisDistributedLock
    RedisDistributedLock --> RedisClient : uses
    DistributedLock ..> LockHandle : returns
    FencedResource ..> LockHandle : validates
```

```mermaid
sequenceDiagram
    participant App1 as Node A
    participant Lock as Lock Store
    participant App2 as Node B
    participant Resource as Shared Resource
    App1->>Lock: acquire(job-invoice, ttl 30s)
    Lock-->>App1: acquired, token 41
    App2->>Lock: acquire(job-invoice, ttl 30s)
    Lock-->>App2: denied, already held
    App1->>Lock: renew(handle, ttl 30s)
    Lock-->>App1: renewed
    App1->>Resource: apply work with token 41
    App1->>Lock: release(handle)
    App2->>Lock: acquire(job-invoice, ttl 30s)
    Lock-->>App2: acquired, token 42
```

## Example (Java)

```java
import java.time.Duration;

public interface DistributedLock {
    LockHandle acquire(String key, Duration ttl);
    boolean renew(LockHandle handle, Duration ttl);
    boolean release(LockHandle handle);
}

public record LockHandle(String key, String ownerId, long fencingToken) {
}

public record LockedJob(DistributedLock lock) {
    public void runOnce(String jobKey, Runnable work) {
        LockHandle handle = lock.acquire(jobKey, Duration.ofSeconds(30));
        if (handle == null) {
            return;
        }
        try {
            work.run();
        } finally {
            lock.release(handle);
        }
    }
}
```

The lock uses a unique owner ID, a TTL, and owner-checked release; a fencing token protects the resource if an expired owner resumes work.

## Related Patterns

- **Leader Election** is often implemented using a distributed lock or lease.
- **Idempotent Consumer** reduces harm when a lock expires and work is retried.
- **Saga** and **Process Manager** instances may use a lock to ensure only one coordinator is active.
