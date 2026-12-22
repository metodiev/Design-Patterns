# Circuit Breaker Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Prevent cascading failures by stopping calls to a failing service for a period of time and failing fast.

A circuit breaker monitors calls to a remote service. When failures exceed a threshold, the circuit opens and calls fail immediately without waiting for timeouts. After a cool-down period, a trial call checks whether the service has recovered.

## Problem

When a remote service becomes slow or unavailable, callers can block on timeouts, exhaust thread pools, and propagate failure throughout the system. Retrying aggressively makes the overload worse.

The Circuit Breaker pattern protects the caller and the failing service by switching off calls during an unhealthy period.

## States

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : failure threshold reached
    Open --> HalfOpen : timeout elapsed
    HalfOpen --> Closed : trial call succeeds
    HalfOpen --> Open : trial call fails
```

- **Closed** — calls pass through; failures are counted.
- **Open** — calls fail fast without contacting the service.
- **Half-Open** — a limited trial call checks whether the service recovered.

## When to Use

- When calling remote services, databases, or third-party APIs that can fail.
- When you need to fail fast instead of waiting for timeouts.
- When cascading failures could bring down the caller.
- When you want to give a failing dependency time to recover.

## When Not to Use

- When failures are local and fast; a simple exception is enough.
- When every call must succeed and failing fast is unacceptable.
- When there is no meaningful fallback or error handling strategy.

## Pros

1. Prevents cascading failures and resource exhaustion.
2. Fails fast, improving responsiveness during outages.
3. Gives failing services time to recover.
4. Can be combined with retries, timeouts, and fallbacks.

## Cons

1. Adds state and tuning parameters.
2. Thresholds and timeouts can be difficult to choose.
3. A circuit that opens too eagerly may reject valid calls.

## Structure

```mermaid
classDiagram
    class CircuitBreaker {
        -State state
        -int failureCount
        -int failureThreshold
        -long openUntil
        +execute(Supplier call) T
        -onSuccess() void
        -onFailure() void
    }
    class State {
        <<enumeration>>
        CLOSED
        OPEN
        HALF_OPEN
    }
    class RemoteService {
        +call() String
    }
    class Client
    CircuitBreaker --> State
    CircuitBreaker ..> RemoteService : protects calls to
    Client --> CircuitBreaker : invokes through
```

```mermaid
sequenceDiagram
    participant Client
    participant Breaker as CircuitBreaker
    participant Service as RemoteService
    Client->>Breaker: execute(call)
    alt circuit is CLOSED
        Breaker->>Service: call()
        alt success
            Service-->>Breaker: result
            Breaker-->>Client: result
        else failure
            Service-->>Breaker: exception
            Breaker->>Breaker: increment failure count
            Breaker-->>Client: exception
        end
    else circuit is OPEN
        Breaker-->>Client: fail fast
    end
```

## Code Example (Java)

```java
import java.time.Instant;
import java.util.function.Supplier;

public class CircuitBreaker {
    public enum State {
        CLOSED,
        OPEN,
        HALF_OPEN
    }

    private final int failureThreshold;
    private final long openTimeoutMillis;
    private State state = State.CLOSED;
    private int failureCount;
    private long openUntil;

    public CircuitBreaker(int failureThreshold, long openTimeoutMillis) {
        this.failureThreshold = failureThreshold;
        this.openTimeoutMillis = openTimeoutMillis;
    }

    public synchronized <T> T execute(Supplier<T> call) {
        if (state == State.OPEN) {
            if (Instant.now().toEpochMilli() >= openUntil) {
                state = State.HALF_OPEN;
            } else {
                throw new IllegalStateException("Circuit is OPEN");
            }
        }

        try {
            T result = call.get();
            onSuccess();
            return result;
        } catch (RuntimeException e) {
            onFailure();
            throw e;
        }
    }

    private void onSuccess() {
        failureCount = 0;
        state = State.CLOSED;
    }

    private void onFailure() {
        failureCount++;
        if (state == State.HALF_OPEN || failureCount >= failureThreshold) {
            state = State.OPEN;
            openUntil = Instant.now().toEpochMilli() + openTimeoutMillis;
        }
    }

    public synchronized State getState() {
        return state;
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        CircuitBreaker breaker = new CircuitBreaker(2, 5000);

        for (int i = 0; i < 3; i++) {
            try {
                breaker.execute(() -> {
                    throw new RuntimeException("Remote service is down");
                });
            } catch (RuntimeException e) {
                System.out.println("Call failed: " + e.getMessage());
            }
        }
        System.out.println("Circuit state: " + breaker.getState());
    }
}
```

## Related Patterns

- **Retry** handles transient failures; Circuit Breaker stops calls when failures are persistent.
- **Bulkhead** isolates resources so one failing dependency does not exhaust all resources.
- **Timeout** bounds how long a single call may take.
- **Fallback** provides an alternative result when the circuit is open.
- **Proxy** is a common way to wrap a remote service with circuit breaker behavior.
