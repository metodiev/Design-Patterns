# Fallback Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Provide an alternative response or behavior when a primary operation fails or is unavailable, so the system can continue to function.

## Problem

Remote calls fail for many reasons: timeouts, errors, open circuits, or overload. If every failure becomes an error to the user, the system feels fragile even when the problem is localized.

A fallback gives the caller a safe default, cached value, or secondary path instead of propagating the failure.

## When to Use

- When a dependency can fail but a degraded response is acceptable.
- When you can serve cached data, a default value, or a static message.
- When a secondary provider or read replica can take over.
- When you combine fallback with Circuit Breaker, Timeout, or Retry.

## When Not to Use

- When no meaningful degraded response exists.
- When returning stale or incorrect data would cause harm.
- When failures must surface immediately for correctness or compliance.
- When fallback hides serious faults without monitoring.

## Pros

1. Improves availability and user experience during partial failures.
2. Allows graceful degradation instead of full errors.
3. Provides time for a failing dependency to recover.
4. Encourages explicit design of failure behavior.

## Cons

1. Fallback data may be stale or incomplete.
2. Masks underlying failures if not monitored.
3. Adds branches and testing complexity.
4. Can create inconsistent user experiences.

## Structure

```mermaid
classDiagram
    class Client
    class FallbackExecutor {
        +execute(Supplier primary, Supplier fallback) T
    }
    class PrimaryService {
        +fetch() Data
    }
    class FallbackProvider {
        +defaultData() Data
    }
    Client --> FallbackExecutor : invokes
    FallbackExecutor ..> PrimaryService : tries first
    FallbackExecutor ..> FallbackProvider : uses on failure
```

```mermaid
sequenceDiagram
    participant Client
    participant Executor as FallbackExecutor
    participant Primary as PrimaryService
    participant Backup as FallbackProvider
    Client->>Executor: execute()
    Executor->>Primary: fetch()
    alt primary succeeds
        Primary-->>Executor: data
        Executor-->>Client: data
    else primary fails
        Primary-->>Executor: error
        Executor->>Backup: defaultData()
        Backup-->>Executor: degraded data
        Executor-->>Client: degraded data
    end
```

## Example (Java)

```java
import java.util.function.Supplier;

public class FallbackExecutor {
    public <T> T execute(Supplier<T> primary, Supplier<T> fallback) {
        try {
            return primary.get();
        } catch (RuntimeException e) {
            System.out.println("Primary failed: " + e.getMessage());
            return fallback.get();
        }
    }
}
```

### Usage

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        FallbackExecutor executor = new FallbackExecutor();

        List<String> products = executor.execute(
            () -> { throw new RuntimeException("inventory service unavailable"); },
            () -> List.of("cached product"));

        System.out.println(products);
    }
}
```

Use fallbacks that are safe: cached reads, defaults, static content, or a secondary provider. Log every fallback and monitor the fallback rate so real failures are not hidden.

## Related Patterns

- **Circuit Breaker** prevents calls to a failing service; Fallback supplies the alternative result.
- **Retry** attempts the primary operation again; Fallback handles the case where it still fails.
- **Timeout** bounds waiting; Fallback handles what happens afterward.
- **Cache-Aside** can provide cached data as a fallback source.
- **Throttling** can trigger degraded responses that a fallback supplies.
