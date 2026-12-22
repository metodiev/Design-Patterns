# Retry Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Automatically retry an operation that failed because of a transient fault, using a bounded number of attempts and a backoff strategy.

## Problem

Distributed systems experience temporary failures: network blips, brief service restarts, throttling, or transient database errors. Failing immediately on a temporary error makes the system less reliable than necessary.

Retrying blindly, however, can overload a struggling service and amplify failures. A good retry strategy limits attempts, waits with backoff, and only retries operations that are safe to repeat.

## When to Use

- When failures are expected to be transient, such as network timeouts or temporary unavailability.
- When operations are **idempotent** or safe to repeat.
- When the latency budget allows for retries.
- When you can combine retries with timeouts and a circuit breaker.

## When Not to Use

- When the operation is not idempotent and duplicate execution would cause harm.
- When the error is permanent, such as validation errors or 4xx client errors.
- When retrying would exhaust the caller's thread pool or overload the dependency.
- When the operation has a strict latency budget that retries would exceed.

## Strategies

1. **Fixed delay** — wait the same amount of time between attempts.
2. **Exponential backoff** — increase the delay after each failure.
3. **Exponential backoff with jitter** — add randomness to avoid synchronized retry storms.
4. **Retry budget** — cap the total number of retries across all callers.

## Flow

```mermaid
flowchart TD
    A["Start operation"] --> B["Attempt call"]
    B --> C{"Success?"}
    C -->|Yes| D["Return result"]
    C -->|No| E{"Attempts remaining?"}
    E -->|No| F["Throw last error"]
    E -->|Yes| G["Wait backoff delay"]
    G --> B
    D --> H["End"]
    F --> H
```

## Structure

```mermaid
classDiagram
    class Client
    class RetryPolicy {
        -int maxAttempts
        -long baseDelayMillis
        +execute(Supplier operation) T
        -sleep(long millis) void
    }
    class RemoteService {
        +fetch() String
    }
    Client --> RetryPolicy : executes operation
    RetryPolicy ..> RemoteService : retries calls to
```

```mermaid
sequenceDiagram
    participant Client
    participant Policy as RetryPolicy
    participant Service as RemoteService
    Client->>Policy: execute(fetch)
    loop up to maxAttempts
        Policy->>Service: fetch()
        alt success
            Service-->>Policy: result
            Policy-->>Client: result
        else transient failure
            Service-->>Policy: exception
            Policy->>Policy: exponential backoff
        end
    end
    Policy-->>Client: throw last exception
```

## Code Example (Java)

```java
import java.util.function.Supplier;

public class RetryPolicy {
    private final int maxAttempts;
    private final long baseDelayMillis;

    public RetryPolicy(int maxAttempts, long baseDelayMillis) {
        if (maxAttempts < 1) {
            throw new IllegalArgumentException("maxAttempts must be at least 1");
        }
        this.maxAttempts = maxAttempts;
        this.baseDelayMillis = baseDelayMillis;
    }

    public <T> T execute(Supplier<T> operation) {
        RuntimeException lastError = null;

        for (int attempt = 1; attempt <= maxAttempts; attempt++) {
            try {
                return operation.get();
            } catch (RuntimeException e) {
                lastError = e;
                if (attempt == maxAttempts) {
                    break;
                }
                long delay = baseDelayMillis * (1L << (attempt - 1));
                sleep(delay);
            }
        }

        throw new IllegalStateException(
                "Operation failed after " + maxAttempts + " attempts", lastError);
    }

    private void sleep(long millis) {
        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Retry interrupted", e);
        }
    }
}
```

### Usage

```java
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    public static void main(String[] args) {
        AtomicInteger attempts = new AtomicInteger();
        RetryPolicy retryPolicy = new RetryPolicy(3, 100);

        String result = retryPolicy.execute(() -> {
            int attempt = attempts.incrementAndGet();
            if (attempt < 3) {
                throw new RuntimeException("Transient failure " + attempt);
            }
            return "Success on attempt " + attempt;
        });

        System.out.println(result);
    }
}
```

## Practical Guidance

- Retry only **idempotent** operations, or ensure deduplication.
- Add **jitter** to exponential backoff in large systems.
- Cap delays and total attempts.
- Combine with **Circuit Breaker** so retries do not hammer a failing dependency.
- Set a **Timeout** on each attempt.

## Related Patterns

- **Circuit Breaker** stops repeated attempts when a dependency is unhealthy.
- **Timeout** prevents a single attempt from blocking forever.
- **Bulkhead** isolates retry traffic so it cannot consume all resources.
- **Rate Limiter** protects dependencies from being overwhelmed by retries.
- **Proxy** can transparently wrap a service call with retry logic.
