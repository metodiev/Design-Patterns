# Competing Consumers Pattern

> This pattern is an enterprise integration pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Allow multiple consumers to read from the same message channel concurrently so that messages are processed in parallel and throughput can scale.

## Problem

A single consumer reading from a queue can become a bottleneck when message volume grows. Processing is sequential and slow messages delay everything behind them. Adding consumers to a point-to-point channel naively would cause multiple delivery or race conditions.

Competing Consumers let several consumer instances share one channel. Each message is delivered to exactly one consumer, enabling horizontal scaling and load balancing.

```mermaid
flowchart LR
    A["Message Channel"] --> C1["Consumer 1"]
    A --> C2["Consumer 2"]
    A --> C3["Consumer 3"]
```

## When to Use

- When message volume exceeds what one consumer can handle.
- When you need to scale processing horizontally.
- When slow or variable workloads must be balanced.
- When messages are independent and order does not matter.

## When Not to Use

- When strict message ordering is required.
- When each message must be processed by a specific consumer.
- When consumers are not safe against duplicate delivery.
- When the bottleneck is the downstream resource, not consumer capacity.

## Pros

1. Scales throughput by adding consumers.
2. Naturally balances load across instances.
3. Improves resilience when a consumer fails.
4. Keeps slow messages from blocking the entire queue.

## Cons

1. Breaks global message ordering.
2. Requires coordination and visibility-timeout handling.
3. Duplicate processing can occur on redelivery.
4. Harder to reason about and debug concurrency.

## Structure

```mermaid
classDiagram
    class MessageChannel {
        -Queue queue
        +send(Message message) void
        +receive() Message
    }
    class Consumer {
        +onMessage(Message message) void
    }
    class ConsumerPool {
        -List consumers
        +start() void
    }
    ConsumerPool --> Consumer : manages
    Consumer --> MessageChannel : competes to read
```

```mermaid
sequenceDiagram
    participant Queue as MessageChannel
    participant C1 as Consumer1
    participant C2 as Consumer2
    Queue->>C1: deliver(message 1)
    Queue->>C2: deliver(message 2)
    par parallel processing
        C1->>C1: process message 1
        C2->>C2: process message 2
    end
    C1-->>Queue: acknowledge 1
    C2-->>Queue: acknowledge 2
```

## Code Example (Java)

```java
import java.util.Queue;
import java.util.concurrent.ConcurrentLinkedQueue;

public class CompetingConsumers {
    private final Queue<String> queue = new ConcurrentLinkedQueue<>();

    public void send(String message) {
        queue.add(message);
    }

    public void startConsumers(int count) {
        for (int i = 0; i < count; i++) {
            String name = "consumer-" + i;
            Thread.ofVirtual().start(() -> {
                while (true) {
                    String message = queue.poll();
                    if (message != null) {
                        System.out.println(name + " handled " + message);
                    }
                }
            });
        }
    }
}
```

## Practical Guidance

- Make consumers idempotent to handle redelivery safely.
- Tune visibility timeout or prefetch so one consumer does not starve others.
- Do not rely on ordering across consumers.
- Monitor queue depth and consumer lag to scale dynamically.

## Related Patterns

- **Producer-Consumer** is the in-process model this pattern scales out.
- **Message Channel** is the shared queue consumers read from.
- **Message Router** can route ordered messages to dedicated channels.
- **Retry** and **Dead Letter Channel** handle failures per consumer.
- **Thread Pool** bounds concurrency inside each consumer.
