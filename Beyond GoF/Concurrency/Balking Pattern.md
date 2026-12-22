# Balking Pattern

> This pattern is a concurrency pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Execute an operation only when the object is in an appropriate state; otherwise return immediately without waiting and without changing the object.

## Problem

Some operations are valid only once or only under specific conditions, such as saving only when data has changed or shutting down only once. If concurrent callers race or block, they may repeat work, overwrite state, or waste time waiting for a condition that can no longer occur.

Balking checks a guard condition under the object's lock and returns at once when the guard is false.

```mermaid
stateDiagram-v2
    [*] --> Clean
    Clean --> Dirty : update(content)
    Dirty --> Dirty : update(content)
    Clean --> Clean : save() - balked
    Dirty --> Clean : save() - persisted
    Clean --> ShutDown : shutdown()
    Dirty --> ShutDown : shutdown()
    ShutDown --> ShutDown : all calls balked
    ShutDown --> [*]
```

## When to Use

- When an operation should run at most once, such as initialization or shutdown.
- When repeated calls are expected and should be ignored if work is not needed.
- When rejecting a request immediately is better than blocking the caller.
- When implementing idempotent commands or lazy initialization.

## When Not to Use

- When callers must wait until the operation becomes possible; use Guarded Suspension instead.
- When the caller needs a detailed reason for failure; return a status object or exception.
- When state checks are expensive or must consider many objects together.

## Pros

1. Prevents duplicate work and inconsistent state under concurrency.
2. Avoids blocking callers when the operation cannot proceed.
3. Keeps critical sections short and simple.
4. Makes operations idempotent and safe to retry.

## Cons

1. Callers must inspect a return value to learn that the call was ignored.
2. Guard conditions add branching and state flags.
3. Return values may hide legitimate failures if not designed carefully.

## Structure

```mermaid
classDiagram
    class Client
    class StatefulService {
        -boolean dirty
        -boolean shutdown
        +update(String content) void
        +save() boolean
        +shutdown() void
    }
    Client --> StatefulService : calls
```

```mermaid
sequenceDiagram
    participant Client
    participant Service as StatefulService
    Client->>Service: save()
    alt dirty is false
        Service-->>Client: false (balked)
    else dirty is true
        Service->>Service: persist content
        Service->>Service: set dirty = false
        Service-->>Client: true
    end
```

## Code Example (Java)

```java
public class Document {
    private String content = "";
    private boolean dirty = false;
    private boolean shutdown = false;

    public synchronized void update(String content) {
        if (shutdown) {
            return;
        }
        this.content = content;
        this.dirty = true;
    }

    public synchronized boolean save() {
        if (shutdown || !dirty) {
            return false;
        }
        System.out.println("Saving: " + content);
        dirty = false;
        return true;
    }

    public synchronized void shutdown() {
        if (shutdown) {
            return;
        }
        shutdown = true;
        System.out.println("Shut down");
    }

    public static void main(String[] args) {
        Document document = new Document();
        System.out.println("save before update: " + document.save());
        document.update("hello");
        System.out.println("save after update: " + document.save());
        System.out.println("save again: " + document.save());
        document.shutdown();
        document.shutdown();
    }
}
```

## Related Patterns

- **Guarded Suspension** blocks the caller until the guard becomes true; Balking returns immediately.
- **Monitor Object** provides the locking context in which the guard is checked.
- **Lazy Initialization** is a common balking scenario when initialization must happen once.
- **Active Object** can queue requests, while Balking can discard redundant ones.
- **Double-Checked Locking** combines a guard check with lazy initialization.
