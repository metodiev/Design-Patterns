# Queue-Based Load Leveling Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Use a queue between a producer and a consumer to buffer bursts of work and smooth the load on the consuming service.

The producer enqueues tasks and returns quickly; a worker processes tasks at its own sustainable rate. The queue absorbs spikes and decouples the two sides.

## Problem

A service can receive sudden bursts of requests that exceed its capacity. If producers call the consumer directly, spikes cause timeouts, failures, or over-provisioning for peak load. Idle capacity during quiet periods is wasted.

A queue acts as a buffer so producers and consumers do not need to run at the same rate.

## When to Use

- When traffic is bursty and the consumer has limited capacity.
- When work can be processed asynchronously.
- When producers should not wait for slow consumers.
- When you want to scale consumer capacity independently.

## When Not to Use

- When the caller needs an immediate response from the work.
- When ordering or exactly-once semantics are required and the queue does not guarantee them.
- When queue latency exceeds acceptable response times.
- When tasks cannot be retried safely.

## Pros

1. Absorbs traffic spikes and protects the consumer.
2. Decouples producers from consumers.
3. Allows consumers to scale independently and work at a steady rate.
4. Improves reliability by buffering work during consumer outages.

## Cons

1. Adds latency and asynchronous complexity.
2. Queues can become bottlenecks or accumulate stale work.
3. Requires handling duplicate, lost, or failed messages.
4. Increases operational surface with broker infrastructure.

## Structure

```mermaid
flowchart LR
    P["Producers"] -->|"enqueue tasks"| Q["Task Queue"]
    Q -->|"dequeue at steady rate"| W1["Worker 1"]
    Q --> W2["Worker 2"]
    Q --> W3["Worker 3"]
    W1 --> Store["Data store"]
    W2 --> Store
    W3 --> Store
```

```mermaid
sequenceDiagram
    participant Producer
    participant Queue
    participant Worker
    participant Store as DataStore
    Producer->>Queue: enqueue(task)
    Queue-->>Producer: accepted
    Note over Producer: Producer continues without waiting
    Queue->>Worker: deliver(task)
    Worker->>Store: process(task)
    Store-->>Worker: done
    Worker->>Queue: acknowledge(task)
```

## Example (Java)

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public class LoadLevelingQueue {
    private final BlockingQueue<String> queue = new ArrayBlockingQueue<>(100);

    public boolean submit(String task) {
        return queue.offer(task);
    }

    public String takeTask() throws InterruptedException {
        return queue.take();
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) throws Exception {
        LoadLevelingQueue leveling = new LoadLevelingQueue();
        leveling.submit("send invoice 1");
        leveling.submit("send invoice 2");

        System.out.println("Producer finished submitting");
        System.out.println("Worker got: " + leveling.takeTask());
    }
}
```

In production, use a durable broker such as RabbitMQ, Azure Service Bus, or Amazon SQS, with retries, dead-letter queues, and monitoring of queue length and age. Autoscale workers based on queue depth while keeping consumer rate within downstream capacity.

## Related Patterns

- **Competing Consumers** lets multiple workers drain the same queue.
- **Rate Limiter** sheds or rejects excess load; Queue-Based Load Leveling buffers it.
- **Retry** handles transient failures while processing queued work.
- **Outbox** and **Compensating Transaction** support reliable consistency with queued operations.
- **Circuit Breaker** can pause consumers when downstream services fail.
