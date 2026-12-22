# Producer-Consumer Pattern

> This pattern is a concurrency pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Decouple producers of data from consumers by placing a shared buffer or queue between them. Producers add items; consumers take items asynchronously.

## Problem

If a producer and consumer run at different speeds, tight coupling causes problems:

- A fast producer can overwhelm a slow consumer.
- A slow producer can leave a consumer idle.
- Direct method calls block the producer until processing finishes.

A bounded buffer lets the producer and consumer run concurrently while managing backpressure.

```mermaid
flowchart LR
    P["Producer"] -->|"put(item)"| B["Bounded Blocking Queue"]
    B -->|"take()"| C["Consumer"]
    B -->|"queue full"| W["Producer waits or rejects"]
    B -->|"queue empty"| E["Consumer waits"]
```

## When to Use

- When producers and consumers have different processing speeds.
- When work should be processed asynchronously.
- When you want to smooth out traffic spikes.
- When pipeline stages communicate through queues.

## When Not to Use

- When producer and consumer must execute synchronously in the same transaction.
- When ordering or exactly-once semantics require more complex coordination.
- When a simple direct call is sufficient and latency matters.

## Pros

1. Decouples producers and consumers.
2. Smooths out rate differences and traffic spikes.
3. Enables asynchronous and parallel processing.
4. Makes backpressure explicit through bounded queues.

## Cons

1. Adds concurrency complexity and synchronization concerns.
2. Bounded queues require handling blocking or rejection.
3. Errors and shutdown must be handled carefully.
4. Ordering and delivery guarantees need explicit design.

## Structure

```mermaid
classDiagram
    class Producer {
        -BlockingQueue queue
        +run() void
    }
    class Consumer {
        -BlockingQueue queue
        +run() void
    }
    class BlockingQueue {
        <<interface>>
        +put(Item item) void
        +take() Item
    }
    class ArrayBlockingQueue {
        -int capacity
        +put(Item item) void
        +take() Item
    }
    Producer --> BlockingQueue : produces to
    Consumer --> BlockingQueue : consumes from
    BlockingQueue <|.. ArrayBlockingQueue
```

```mermaid
sequenceDiagram
    participant Producer
    participant Queue as BlockingQueue
    participant Consumer
    Producer->>Queue: put(item 1)
    Queue-->>Producer: accepted
    Consumer->>Queue: take()
    Queue-->>Consumer: item 1
    Consumer->>Consumer: process(item 1)
    Producer->>Queue: put(item 2) when full
    Note over Producer,Queue: Producer blocks until space is available
```

## Code Example (Java)

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        BlockingQueue<Integer> queue = new ArrayBlockingQueue<>(5);

        Thread producer = new Thread(() -> {
            try {
                for (int i = 1; i <= 10; i++) {
                    queue.put(i);
                    System.out.println("Produced: " + i);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "producer");

        Thread consumer = new Thread(() -> {
            try {
                for (int i = 1; i <= 10; i++) {
                    int value = queue.take();
                    System.out.println("Consumed: " + value);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "consumer");

        producer.start();
        consumer.start();
        producer.join();
        consumer.join();
    }
}
```

`ArrayBlockingQueue` provides the blocking behavior: `put` waits when the queue is full and `take` waits when the queue is empty.

## Related Patterns

- **Thread Pool** uses a producer-consumer queue internally.
- **Observer** pushes events to subscribers; Producer-Consumer decouples via a buffer.
- **Mediator** centralizes communication; Producer-Consumer decouples by time.
- **Pipeline / Pipes and Filters** chains multiple producer-consumer stages.
- **Active Object** combines a queue with asynchronous method execution.
