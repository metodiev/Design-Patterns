# Object Pool Pattern

> This pattern is not one of the original Gang of Four (GoF) 23 patterns. It is a resource-management pattern commonly used in server-side and systems programming.

## Intent

Reuse objects that are expensive to create and destroy by keeping a pool of initialized instances.

## Problem

Creating resources such as database connections, threads, sockets, or large buffers is expensive. Creating and destroying them for every request can dominate application performance and put pressure on the operating system or external services.

The Object Pool pattern keeps a collection of reusable objects. Clients acquire an object from the pool, use it, and release it back to the pool.

```mermaid
flowchart LR
    A["Pool created with N resources"] --> B["Client requests resource"]
    B --> C{"Available resource?"}
    C -->|Yes| D["Hand resource to client"]
    C -->|No| E["Wait or fail"]
    D --> F["Client uses resource"]
    F --> G["Client returns resource"]
    G --> H["Reset and validate resource"]
    H --> A
```

## When to Use

- When objects are expensive to initialize or destroy.
- When you need to limit the number of concurrent resources (for example, database connections).
- When a small number of reusable resources can serve many requests.
- When object creation is a measurable performance bottleneck.

## When Not to Use

- When objects are cheap to create and garbage collection handles them efficiently.
- When objects hold state that is hard to reset safely.
- When the pool would add more complexity than the performance benefit.

## Pros

1. Reduces object creation and destruction overhead.
2. Limits resource usage and helps prevent exhaustion.
3. Can improve latency and throughput in high-load systems.
4. Supports predictable resource management.

## Cons

1. Adds complexity around acquisition, release, and lifecycle management.
2. Forgotten releases cause resource leaks.
3. Pooled objects must be reset correctly between uses.
4. Overly large pools waste resources; overly small pools cause contention.

## Structure

```mermaid
classDiagram
    class ObjectPool {
        -Queue available
        -Supplier factory
        +acquire() Resource
        +release(Resource resource) void
    }
    class Resource {
        <<interface>>
        +use() void
        +reset() void
    }
    class Connection {
        -String id
        +use() void
        +reset() void
    }
    class Client
    ObjectPool o-- Resource : manages
    Resource <|.. Connection
    Client --> ObjectPool : acquires and releases
```

```mermaid
sequenceDiagram
    participant Client
    participant Pool as ObjectPool
    participant Resource as Connection
    Client->>Pool: acquire()
    Pool-->>Client: Connection
    Client->>Resource: use()
    Client->>Pool: release(connection)
    Pool->>Resource: reset()
    Pool-->>Client: resource returned
```

## Code Example (Java)

### Resource

```java
public interface Resource {
    void use();
    void reset();
}

public class Connection implements Resource {
    private final String id;

    public Connection(String id) {
        this.id = id;
    }

    @Override
    public void use() {
        System.out.println("Using connection " + id);
    }

    @Override
    public void reset() {
        System.out.println("Resetting connection " + id);
    }
}
```

### Object Pool

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.TimeUnit;
import java.util.function.Supplier;

public class ObjectPool<T extends Resource> {
    private final BlockingQueue<T> available;
    private final Supplier<T> factory;

    public ObjectPool(int maxSize, Supplier<T> factory) {
        this.available = new ArrayBlockingQueue<>(maxSize);
        this.factory = factory;
        for (int i = 0; i < maxSize; i++) {
            available.offer(factory.get());
        }
    }

    public T acquire() throws InterruptedException {
        T resource = available.poll(5, TimeUnit.SECONDS);
        if (resource == null) {
            throw new IllegalStateException("Object pool exhausted");
        }
        return resource;
    }

    public void release(T resource) {
        if (resource == null) {
            return;
        }
        resource.reset();
        if (!available.offer(resource)) {
            throw new IllegalStateException("Resource returned to a full pool");
        }
    }
}
```

### Usage

```java
import java.util.UUID;

public class Main {
    public static void main(String[] args) throws Exception {
        ObjectPool<Connection> pool = new ObjectPool<>(
                2, () -> new Connection(UUID.randomUUID().toString()));

        Connection connection = pool.acquire();
        try {
            connection.use();
        } finally {
            pool.release(connection);
        }
    }
}
```

Always release pooled resources in a `finally` block or with try-with-resources to avoid leaks.

## Related Patterns

- **Singleton** is a pool of size one with global access.
- **Flyweight** shares immutable state among many objects; Object Pool reuses expensive objects.
- **Thread Pool** is an Object Pool specialized for worker threads.
- **Factory Method** is often used to create resources inside the pool.
