# Bulkhead Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Isolate resources into separate pools so that a failure or overload in one part of the system cannot consume all resources and bring down unrelated parts.

The name comes from ship bulkheads: watertight compartments that prevent flooding in one section from sinking the whole ship.

## Problem

If all requests share a single thread pool or connection pool, a slow or failing dependency can exhaust the pool and block unrelated requests. One unhealthy service can then degrade the entire application.

Bulkheads partition resources by dependency or workload so that each part has a bounded share.

```mermaid
flowchart LR
    C["Client requests"] --> A["Bulkhead A: Service A"]
    C --> B["Bulkhead B: Service B"]
    A --> SA["Service A"]
    B --> SB["Service B"]
    A --> R1["Max concurrency: 2"]
    B --> R2["Max concurrency: 2"]
```

## When to Use

- When the application calls multiple downstream services.
- When one dependency can become slow or unavailable.
- When you need to limit concurrency for a specific service or tenant.
- When you want to isolate critical workloads from less important ones.

## When Not to Use

- When the system has a single dependency and no competing workloads.
- When strict concurrency limits would reject legitimate traffic without benefit.
- When the overhead of multiple pools outweighs the isolation benefit.

## Pros

1. Prevents one slow dependency from exhausting shared resources.
2. Limits blast radius of failures.
3. Makes resource usage per dependency predictable.
4. Improves fault isolation and availability.

## Cons

1. Pool sizes must be tuned and monitored.
2. Limits can cause rejections under legitimate high load.
3. Adds complexity to resource management.

## Structure

```mermaid
classDiagram
    class Bulkhead {
        -Semaphore permits
        +Bulkhead(int maxConcurrentCalls)
        +execute(Supplier call) T
    }
    class ServiceA {
        +call() String
    }
    class ServiceB {
        +call() String
    }
    class Client
    Client --> BulkheadA : uses
    Client --> BulkheadB : uses
    BulkheadA ..> ServiceA : protects
    BulkheadB ..> ServiceB : protects
```

```mermaid
sequenceDiagram
    participant Client
    participant Bulkhead
    participant Service as DownstreamService
    Client->>Bulkhead: execute(call)
    alt permits available
        Bulkhead->>Service: call()
        Service-->>Bulkhead: result
        Bulkhead-->>Client: result
    else bulkhead full
        Bulkhead-->>Client: RejectedExecutionException
    end
```

## Code Example (Java)

```java
import java.util.concurrent.RejectedExecutionException;
import java.util.concurrent.Semaphore;
import java.util.function.Supplier;

public class Bulkhead {
    private final Semaphore permits;

    public Bulkhead(int maxConcurrentCalls) {
        if (maxConcurrentCalls < 1) {
            throw new IllegalArgumentException("maxConcurrentCalls must be at least 1");
        }
        this.permits = new Semaphore(maxConcurrentCalls);
    }

    public <T> T execute(Supplier<T> call) {
        if (!permits.tryAcquire()) {
            throw new RejectedExecutionException("Bulkhead is full");
        }
        try {
            return call.get();
        } finally {
            permits.release();
        }
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Bulkhead serviceABulkhead = new Bulkhead(2);
        Bulkhead serviceBBulkhead = new Bulkhead(2);

        String result = serviceABulkhead.execute(() -> "Response from service A");
        System.out.println(result);

        String other = serviceBBulkhead.execute(() -> "Response from service B");
        System.out.println(other);
    }
}
```

For blocking I/O, a bulkhead is often implemented with a dedicated thread pool per dependency. Combine limits with timeouts so slots are not held indefinitely.

## Related Patterns

- **Thread Pool** can serve as a bulkhead by dedicating a pool to a dependency.
- **Circuit Breaker** detects a failing dependency and stops calls; Bulkhead limits concurrent resource usage.
- **Rate Limiter** limits request rate; Bulkhead limits concurrent requests.
- **Object Pool** limits reusable resources and provides a similar isolation mechanism.
- **Proxy** can wrap remote calls with bulkhead behavior.
