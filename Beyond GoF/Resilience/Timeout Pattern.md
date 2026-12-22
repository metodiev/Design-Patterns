# Timeout Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Bound the time a caller waits for an operation, so a slow or unresponsive dependency cannot hold resources forever.

A timeout places an upper limit on each call. If the operation does not finish in time, the caller abandons it, frees its resources, and handles the failure.

## Problem

Remote calls can hang or slow because of network problems, overload, or a failing dependency. Without a limit, the caller waits indefinitely and ties up threads, connections, and memory, so one slow service can stall the entire system.

A timeout converts an unbounded wait into a predictable failure that the caller can handle.

## When to Use

- When calling remote services, databases, message brokers, or third-party APIs.
- When an operation may block indefinitely.
- When the caller has limited threads, connections, or request slots.
- When you need to keep end-to-end latency within an acceptable budget.

## When Not to Use

- When an operation legitimately takes a long time, such as a batch job or large upload.
- When the work cannot be safely abandoned or cancelled.
- When a short timeout would cause false failures under normal load.

## Pros

1. Prevents threads and connections from being held indefinitely.
2. Keeps latency predictable and supports fail-fast behavior.
3. Limits the blast radius of slow dependencies.
4. Works well with Retry, Circuit Breaker, and Fallback.

## Cons

1. Timeouts must be chosen per operation.
2. The remote side may keep processing after the caller gives up.
3. Too-short timeouts cause spurious failures and extra retries.
4. Requires cancellation support to actually release resources.

## Structure

```mermaid
classDiagram
    class Client
    class TimeoutGuard {
        -long timeoutMillis
        +execute(Callable operation) T
    }
    class RemoteService {
        +call() String
    }
    class TimeoutException
    Client --> TimeoutGuard : invokes through
    TimeoutGuard ..> RemoteService : bounds calls to
    TimeoutGuard ..> TimeoutException : throws
```

```mermaid
sequenceDiagram
    participant Client
    participant Guard as TimeoutGuard
    participant Service as RemoteService
    Client->>Guard: execute(operation)
    Guard->>Service: call()
    alt completes within timeout
        Service-->>Guard: result
        Guard-->>Client: result
    else timeout exceeded
        Guard-->>Client: TimeoutException
        Guard->>Service: cancel()
    end
```

## Example (Java)

```java
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.TimeoutException;

public class TimeoutGuard {
    private final long timeoutMillis;
    private final ExecutorService executor = Executors.newCachedThreadPool();

    public TimeoutGuard(long timeoutMillis) {
        this.timeoutMillis = timeoutMillis;
    }

    public <T> T execute(Callable<T> operation) throws Exception {
        Future<T> future = executor.submit(operation);
        try {
            return future.get(timeoutMillis, TimeUnit.MILLISECONDS);
        } catch (TimeoutException e) {
            future.cancel(true);
            throw new TimeoutException("Operation exceeded " + timeoutMillis + " ms");
        }
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        TimeoutGuard guard = new TimeoutGuard(500);

        try {
            System.out.println(guard.execute(() -> {
                Thread.sleep(2000);
                return "late response";
            }));
        } catch (Exception e) {
            System.out.println("Call gave up: " + e.getMessage());
        }
    }
}
```

Set timeouts from the downstream service's latency profile and the caller's end-to-end budget, and combine them with cancellation so abandoned work stops.

## Related Patterns

- **Retry** repeats failed calls; Timeout stops a single call from waiting forever.
- **Circuit Breaker** counts timed-out calls as failures and opens when they persist.
- **Fallback** offers an alternative result when a timeout occurs.
- **Bulkhead** limits concurrent calls so timeouts do not exhaust shared resources.
