# Half-Sync/Half-Async Pattern

> This pattern is a concurrency pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Separate asynchronous event handling from synchronous request processing into two layers connected by a queue, combining non-blocking responsiveness with simple blocking business logic.

## Problem

A system needs both fast, responsive handling of external events and potentially slow synchronous processing. Running everything in one event loop blocks on slow work; running everything in blocking threads wastes resources and complicates I/O multiplexing.

Half-Sync/Half-Async places a non-blocking asynchronous layer above a synchronous layer and passes requests through a queue.

```mermaid
flowchart TB
    C["Clients"] --> A["Asynchronous layer (event loop, non-blocking I/O)"]
    A -->|"enqueue request"| Q["Queue"]
    Q --> W1["Worker thread 1"]
    Q --> W2["Worker thread 2"]
    W1 --> S["Synchronous layer (blocking processing)"]
    W2 --> S
    S -->|"completion event"| A
```

## When to Use

- When external I/O events must be handled without blocking.
- When processing logic is blocking and easier to write sequentially.
- When you want bounded concurrency for expensive work.
- When building servers or protocols with distinct I/O and business layers.

## When Not to Use

- When all work is non-blocking and can live in one event loop.
- When synchronous processing must respond in real time with no queuing delay.
- When the extra layering and queue overhead outweigh the benefit.

## Pros

1. Keeps the asynchronous layer responsive.
2. Allows blocking logic in synchronous workers, simplifying code.
3. Bounds concurrency with a controllable worker pool.
4. Clear separation of concerns between I/O and processing.

## Cons

1. Queue handoffs add latency and another failure point.
2. Shared state coordination between layers needs care.
3. Shutdown and error propagation span both layers.
4. Tuning queue size and worker count is nontrivial.

## Structure

```mermaid
sequenceDiagram
    participant Client
    participant Async as AsyncLayer
    participant Queue
    participant Worker
    participant Sync as SyncLayer
    Client->>Async: send request
    Async->>Queue: enqueue(request)
    Note over Async: returns to event loop immediately
    Worker->>Queue: dequeue()
    Worker->>Sync: process(request)
    Sync-->>Worker: result
    Worker->>Async: post completion event
    Async-->>Client: send response
```

## Code Example (Java)

```java
import java.util.concurrent.*;

public class HalfSyncHalfAsync {
    private final BlockingQueue<String> queue = new LinkedBlockingQueue<>();
    private final ExecutorService syncWorkers = Executors.newFixedThreadPool(2);
    private final ScheduledExecutorService asyncLayer =
            Executors.newSingleThreadScheduledExecutor();

    public void start() {
        asyncLayer.scheduleAtFixedRate(
                () -> queue.offer("request-" + System.nanoTime()),
                0, 50, TimeUnit.MILLISECONDS);

        for (int i = 0; i < 2; i++) {
            syncWorkers.submit(this::runWorker);
        }
    }

    private void runWorker() {
        try {
            while (!Thread.currentThread().isInterrupted()) {
                String request = queue.take();
                processSynchronously(request);
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    private void processSynchronously(String request) {
        try {
            Thread.sleep(20);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        System.out.println(Thread.currentThread().getName() + " handled " + request);
    }

    public static void main(String[] args) throws InterruptedException {
        HalfSyncHalfAsync system = new HalfSyncHalfAsync();
        system.start();
        Thread.sleep(300);
        system.asyncLayer.shutdownNow();
        system.syncWorkers.shutdownNow();
    }
}
```

## Related Patterns

- **Reactor** is often used to implement the asynchronous layer.
- **Proactor** provides asynchronous completion handling as an alternative top layer.
- **Leader/Follower** offers another model for dispatching incoming events.
- **Producer-Consumer** describes the queue between the two layers.
- **Thread Pool** executes the synchronous processing layer.
