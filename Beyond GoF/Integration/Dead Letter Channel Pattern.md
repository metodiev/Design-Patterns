# Dead Letter Channel Pattern

> This pattern is an enterprise integration pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Route undeliverable messages to a dedicated channel, together with the reason for failure, so that they can be inspected, alerted on, and reprocessed.

## Problem

Messaging systems occasionally receive messages that cannot be processed: the payload is malformed, a required service is unavailable after retries, or no consumer can handle the message. Looping forever or silently discarding such messages causes lost data or blocked queues.

A Dead Letter Channel captures failed messages along with failure metadata so operators or automated processes can handle them later.

```mermaid
flowchart LR
    A["Message"] --> B{"Processed?"}
    B -->|"Yes"| C["Acknowledge"]
    B -->|"No"| D["Retry"]
    D -->|"Exhausted"| E["Dead Letter Channel"]
    E --> F["Alert and Inspect"]
```

## When to Use

- When messages can fail permanently and must not be lost.
- When you want to isolate poison messages so healthy ones keep flowing.
- When failed messages need inspection and reprocessing.
- When operations requires visibility into integration failures.

## When Not to Use

- When a message can be safely discarded without consequence.
- When failures are purely transient and retries always resolve them.
- When there is no operational process to review dead letters.
- When compliance forbids retaining failed payloads.

## Pros

1. Prevents poison messages from blocking queues.
2. Preserves failed messages for audit and replay.
3. Provides visibility into integration failures.
4. Enables controlled reprocessing after a fix.

## Cons

1. Dead letter queues can fill up if ignored.
2. Reprocessing needs idempotent consumers.
3. Metadata and retention policies must be designed.
4. Requires monitoring and alerting to be useful.

## Structure

```mermaid
classDiagram
    class Message {
        +String id
        +String payload
    }
    class DeadLetterChannel {
        +send(Message message, String reason) void
    }
    class Consumer {
        -int maxRetries
        +consume(Message message) void
    }
    class Alerting {
        +notify(DeadLetterEntry entry) void
    }
    Consumer --> Message : processes
    Consumer --> DeadLetterChannel : routes failures
    DeadLetterChannel --> Alerting : reports
```

```mermaid
sequenceDiagram
    participant Queue
    participant Consumer
    participant DLQ as DeadLetterChannel
    participant Operator
    Queue->>Consumer: deliver(message)
    Consumer->>Consumer: process fails repeatedly
    Consumer->>DLQ: send(message, reason)
    DLQ->>Operator: alert(failed message)
    Operator->>Queue: replay after fix
```

## Code Example (Java)

```java
import java.util.ArrayList;
import java.util.List;

public class DeadLetterChannel {
    private final List<String> deadLetters = new ArrayList<>();

    public void send(String messageId, String reason) {
        deadLetters.add(messageId + ":" + reason);
    }

    public List<String> inspect() {
        return List.copyOf(deadLetters);
    }
}

public class Consumer {
    private final int maxRetries;
    private final DeadLetterChannel deadLetterChannel;

    public Consumer(int maxRetries, DeadLetterChannel deadLetterChannel) {
        this.maxRetries = maxRetries;
        this.deadLetterChannel = deadLetterChannel;
    }

    public void consume(String messageId, Runnable handler) {
        int attempts = 0;
        while (attempts < maxRetries) {
            try {
                handler.run();
                return;
            } catch (RuntimeException e) {
                attempts++;
            }
        }
        deadLetterChannel.send(messageId, "max retries exceeded");
    }
}
```

## Practical Guidance

- Store failure reason, timestamp, and attempt count with each message.
- Monitor dead letter depth and alert on growth.
- Provide a safe replay mechanism with idempotent consumers.
- Set retention policies to control storage and privacy.

## Related Patterns

- **Retry** handles transient failures before dead-lettering.
- **Circuit Breaker** stops repeated calls to an unhealthy dependency.
- **Idempotent Receiver** makes replay safe.
- **Message Router** can direct failing messages to the dead letter channel.
- **Guaranteed Delivery** works with this pattern to avoid lost messages.
