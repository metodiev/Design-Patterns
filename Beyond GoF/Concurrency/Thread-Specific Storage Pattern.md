# Thread-Specific Storage Pattern

> This pattern is a concurrency pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Provide each thread with its own instance of data without passing it explicitly through method calls, avoiding synchronization on shared state.

## Problem

Some data must belong to a single thread, such as a transaction context, security principal, or a non-thread-safe helper like `SimpleDateFormat`. Passing the context through every method clutters APIs, while sharing it across threads requires locking.

Thread-Specific Storage associates values with the current thread, so each thread reads and writes its own independent copy.

```mermaid
flowchart LR
    T1["Thread 1"] --> M["Thread-local map"]
    T2["Thread 2"] --> M
    T3["Thread 3"] --> M
    M --> V1["Context for Thread 1"]
    M --> V2["Context for Thread 2"]
    M --> V3["Context for Thread 3"]
```

## When to Use

- When per-thread context must be accessible across many methods.
- When wrapping non-thread-safe objects such as formatters or parsers.
- When refactoring legacy APIs that cannot accept a context parameter.
- When thread pools reuse threads and isolated per-request state is needed.

## When Not to Use

- When explicit parameter passing is clearer and keeps dependencies visible.
- When execution crosses thread boundaries, such as asynchronous callbacks.
- When thread pools reuse threads without clearing state; leaked values cause bugs.

## Pros

1. Avoids locks because each thread owns its own value.
2. Reduces parameter passing through deep call stacks.
3. Simplifies use of non-thread-safe utilities.
4. Works well with thread pools when values are cleared after use.

## Cons

1. Hidden dependencies make code harder to understand and test.
2. Values can leak between tasks in pooled threads.
3. Does not propagate across asynchronous or child-thread boundaries by default.
4. Lifetime management requires explicit cleanup.

## Structure

```mermaid
classDiagram
    class ThreadLocalStorage {
        -ThreadLocal context
        +setContext(Context context) void
        +getContext() Context
        +clear() void
    }
    class Context {
        -String userId
        -String requestId
    }
    class WorkerThread {
        +run() void
    }
    ThreadLocalStorage --> Context : stores per thread
    WorkerThread --> ThreadLocalStorage : reads and writes
```

```mermaid
sequenceDiagram
    participant Worker as WorkerThread
    participant Storage as ThreadLocalStorage
    participant TL as ThreadLocal
    Worker->>Storage: setContext(context)
    Storage->>TL: set(context)
    Worker->>Storage: getContext()
    TL-->>Storage: context for current thread
    Storage-->>Worker: context
    Worker->>Storage: clear()
    Storage->>TL: remove()
    Note over Worker,Storage: Other threads never see this value
```

## Code Example (Java)

```java
public class RequestContext {
    private static final ThreadLocal<RequestContext> CURRENT = new ThreadLocal<>();

    private final String userId;
    private final String requestId;

    private RequestContext(String userId, String requestId) {
        this.userId = userId;
        this.requestId = requestId;
    }

    public static void set(String userId, String requestId) {
        CURRENT.set(new RequestContext(userId, requestId));
    }

    public static RequestContext get() {
        return CURRENT.get();
    }

    public static void clear() {
        CURRENT.remove();
    }

    public String getUserId() {
        return userId;
    }

    public String getRequestId() {
        return requestId;
    }

    public static void main(String[] args) throws InterruptedException {
        RequestContext.set("alice", "req-1");

        Thread other = new Thread(() -> {
            System.out.println("other initially: " + RequestContext.get());
            RequestContext.set("bob", "req-2");
            System.out.println("other sees: " + RequestContext.get().getUserId());
            RequestContext.clear();
        }, "worker-1");
        other.start();
        other.join();

        System.out.println("main sees: " + RequestContext.get().getUserId());
        RequestContext.clear();
    }
}
```

## Related Patterns

- **Thread Pool** reuses threads, so Thread-Specific Storage values must be cleared between tasks.
- **Active Object** moves work between threads, breaking implicit thread-local context.
- **Monitor Object** protects shared state with locks, while Thread-Specific Storage avoids sharing.
- **Leader/Follower** hands work between pooled threads, requiring careful context handling.
- **Producer-Consumer** crosses thread boundaries, so context must be passed explicitly.
