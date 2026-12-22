# Active Object Pattern

> This pattern is a concurrency pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Decouple method invocation from method execution so that each call runs asynchronously in its own thread of control while the caller immediately receives a Future.

## Problem

Synchronizing every public method on a shared object serializes callers and couples them to the object's execution thread. Long-running methods block callers, and lock contention makes throughput unpredictable.

Active Object introduces a proxy that converts each call into a command, places it in an activation queue, and lets a scheduler execute commands against the servant in a dedicated thread.

## When to Use

- When method calls on an object must not block callers.
- When an object is shared by many threads and operations must be serialized without exposing locks.
- When you want to pipeline requests and control their execution order.

## When Not to Use

- When synchronous execution is required and latency must be minimal.
- When operation ordering or transactional guarantees are too complex to model as queued commands.
- When a simple executor or message queue already satisfies the requirements.

## Pros

1. Callers are decoupled from execution and never block on locks.
2. Serializes access to the servant without client synchronization.
3. Improves responsiveness by returning futures immediately.

## Cons

1. Adds proxy, queue, and scheduler complexity.
2. Debugging and exception propagation become harder.
3. Queued requests consume memory and can accumulate under overload.

## Structure

```mermaid
classDiagram
    class ActiveObject {
        <<interface>>
        +enqueue(String value) Future
    }
    class ActiveObjectProxy {
        -ActivationQueue queue
        -Scheduler scheduler
        +enqueue(String value) Future
    }
    class Servant {
        +process(String value) String
    }
    class ActivationQueue {
        +put(MethodRequest request) void
        +take() MethodRequest
    }
    class Scheduler {
        +dispatch() void
    }
    ActiveObjectProxy ..|> ActiveObject
    ActiveObjectProxy --> ActivationQueue
    ActiveObjectProxy --> Scheduler
    Scheduler --> ActivationQueue
    Scheduler --> Servant
```

```mermaid
sequenceDiagram
    participant Client
    participant Proxy as ActiveObjectProxy
    participant Queue as ActivationQueue
    participant Scheduler
    participant Servant
    Client->>Proxy: enqueue("value")
    Proxy->>Queue: put(request)
    Proxy-->>Client: Future
    Scheduler->>Queue: take()
    Queue-->>Scheduler: request
    Scheduler->>Servant: process("value")
    Servant-->>Scheduler: result
    Scheduler->>Scheduler: future.complete(result)
```

## Code Example (Java)

```java
import java.util.concurrent.*;

public class ActiveObjectExample {
    interface ActiveObject {
        Future<String> enqueue(String value);
    }

    static final class ActiveObjectImpl implements ActiveObject {
        private final BlockingQueue<Runnable> activationQueue = new LinkedBlockingQueue<>();
        private final ExecutorService scheduler = Executors.newSingleThreadExecutor();

        ActiveObjectImpl() {
            scheduler.submit(() -> {
                while (!scheduler.isShutdown()) {
                    try {
                        activationQueue.take().run();
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                        break;
                    }
                }
            });
        }

        public Future<String> enqueue(String value) {
            CompletableFuture<String> future = new CompletableFuture<>();
            activationQueue.offer(() -> {
                try {
                    future.complete(Thread.currentThread().getName() + " processed " + value);
                } catch (RuntimeException e) {
                    future.completeExceptionally(e);
                }
            });
            return future;
        }

        void shutdown() {
            scheduler.shutdownNow();
        }
    }

    public static void main(String[] args) throws Exception {
        ActiveObjectImpl active = new ActiveObjectImpl();
        System.out.println(active.enqueue("job-1").get());
        active.shutdown();
    }
}
```

## Related Patterns

- **Command** encodes each method invocation as an object that can be queued by the proxy.
- **Producer-Consumer** describes the activation queue between proxy and scheduler.
- **Future / Promise** carries the result of an asynchronous method call.
- **Monitor Object** takes the opposite approach by synchronizing callers on the object itself.
