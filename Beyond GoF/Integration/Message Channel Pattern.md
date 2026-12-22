# Message Channel Pattern

> This pattern is an enterprise integration pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Connect two applications through a named conduit that carries messages, decoupling sender from receiver in time, identity, and location.

## Problem

Direct method calls bind a sender to a specific receiver address and require both sides to be available at the same time. As more systems integrate, point-to-point connections multiply into a brittle tangle, and the sender must know details of the receiver's deployment.

A Message Channel provides a logical address for sending messages. The sender writes to the channel and the receiver reads from it; neither knows the other's network location or lifecycle.

```mermaid
flowchart LR
    A["Sender"] --> B["Message Channel"]
    B --> C["Receiver"]
    B --> D["Point-to-Point / Publish-Subscribe"]
```

## When to Use

- When integrating applications that run on different hosts, platforms, or schedules.
- When you want to decouple sender and receiver so either can change independently.
- When moving to asynchronous communication is desirable.
- When multiple consumers or multiple senders must share a logical pipe.

## When Not to Use

- When a simple in-process call is sufficient and no decoupling is needed.
- When the system requires strict synchronous request/response semantics with low latency.
- When operational complexity of a messaging infrastructure is not justified.

## Pros

1. Decouples participants in space, time, and identity.
2. Provides a stable logical address that hides physical topology.
3. Supports both point-to-point and publish-subscribe styles.
4. Enables buffering, load leveling, and asynchronous processing.

## Cons

1. Adds messaging infrastructure and operational overhead.
2. Debugging and tracing span asynchronous boundaries.
3. Requires attention to message ordering, delivery guarantees, and backpressure.
4. Does not, by itself, define what the message means.

## Structure

```mermaid
classDiagram
    class Message {
        +String id
        +String payload
    }
    class MessageChannel {
        <<interface>>
        +send(Message message) void
        +receive() Message
    }
    class PointToPointChannel {
        -Queue queue
        +send(Message message) void
        +receive() Message
    }
    class PublishSubscribeChannel {
        -List subscribers
        +send(Message message) void
        +subscribe(MessageHandler handler) void
    }
    class MessageHandler {
        +onMessage(Message message) void
    }
    MessageChannel <|.. PointToPointChannel
    MessageChannel <|.. PublishSubscribeChannel
    PublishSubscribeChannel --> MessageHandler : notifies
```

```mermaid
sequenceDiagram
    participant Sender
    participant Channel as MessageChannel
    participant Receiver
    Sender->>Channel: send(message)
    Channel-->>Sender: accepted
    Note over Channel: message is buffered
    Channel->>Receiver: receive()
    Receiver-->>Channel: acknowledge
```

## Code Example (Java)

```java
import java.util.Queue;
import java.util.concurrent.ConcurrentLinkedQueue;

public class PointToPointChannel {
    private final Queue<String> queue = new ConcurrentLinkedQueue<>();

    public void send(String message) {
        queue.add(message);
    }

    public String receive() {
        return queue.poll();
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        PointToPointChannel channel = new PointToPointChannel();
        channel.send("order-created");

        String message = channel.receive();
        System.out.println("Handled: " + message);
    }
}
```

## Practical Guidance

- Choose point-to-point when exactly one consumer should process each message.
- Choose publish-subscribe when multiple subscribers need the same event.
- Define delivery semantics: at-most-once, at-least-once, or exactly-once.
- Keep messages self-describing so receivers do not need extra lookup.

## Related Patterns

- **Message Router** decides which channel or receiver handles a message.
- **Message Translator** converts a message to the receiver's format.
- **Dead Letter Channel** handles messages that cannot be delivered.
- **Competing Consumers** let multiple receivers read one channel.
- **Producer-Consumer** is the in-process relative of this pattern.
