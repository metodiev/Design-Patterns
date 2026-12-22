# Idempotent Consumer Pattern

> This pattern is a distributed messaging pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Ensure that a message is processed effectively once, even when the messaging system delivers it multiple times, by tracking consumed message identifiers and ignoring duplicates.

## Problem

Messaging typically guarantees at-least-once delivery. Retries, redelivery after crashes, and event replays can deliver the same message more than once. Side effects such as charging a card or reserving stock become incorrect when duplicated. Exactly-once transport is impractical, so consumers must defend themselves.

## When to Use

- When messages use at-least-once delivery.
- When retries may redeliver a message.
- When processing causes side effects such as payments or inventory changes.
- When consumers replay events after a projection rebuild.

## When Not to Use

- When processing is read-only and has no observable side effects.
- When duplicates are demonstrably harmless for the business operation.
- When the operation is already naturally idempotent, such as an upsert by primary key, and needs no extra tracking.
- When the deduplication store cannot be kept consistent with the business transaction.

## Pros

1. Makes retries safe and improves resilience.
2. Prevents duplicate side effects such as double charges.
3. Works with any broker and does not require special transport features.

## Cons

1. The deduplication store adds state, latency, and operational cost.
2. Requires a stable, unique message identifier from the producer.
3. Retaining identifiers requires a retention policy to bound storage growth.
4. Concurrent duplicate deliveries require atomic check-and-record logic.

## Structure

```mermaid
classDiagram
    class Message {
        +String messageId
        +String payload
    }
    class MessageHandler {
        <<interface>>
        +process(Message message) void
    }
    class ProcessedMessageStore {
        <<interface>>
        +tryMarkProcessed(String messageId) boolean
    }
    class IdempotentConsumer {
        -ProcessedMessageStore store
        -MessageHandler handler
        +handle(Message message) boolean
    }
    IdempotentConsumer --> ProcessedMessageStore : checks and records
    IdempotentConsumer --> MessageHandler : delegates
    IdempotentConsumer ..> Message
```

```mermaid
flowchart TD
    A["Receive message"] --> B{"Message ID already processed?"}
    B -->|"yes"| C["Acknowledge and skip"]
    B -->|"no"| D["Process message and record ID atomically"]
    D --> E["Acknowledge message"]
    D -->|"failure"| F["Do not record ID; retry later"]
```

## Example (Java)

```java
public record Message(String messageId, String payload) {
}

public interface ProcessedMessageStore {
    boolean tryMarkProcessed(String messageId);
}

public class IdempotentConsumer {
    private final ProcessedMessageStore store;
    private final MessageHandler handler;

    public IdempotentConsumer(ProcessedMessageStore store, MessageHandler handler) {
        this.store = store;
        this.handler = handler;
    }

    public boolean handle(Message message) {
        if (!store.tryMarkProcessed(message.messageId())) {
            return false;
        }
        handler.handle(message);
        return true;
    }
}
```

The following sequence shows the duplicate delivery being ignored:

```mermaid
sequenceDiagram
    participant Broker
    participant Consumer as IdempotentConsumer
    participant Store as ProcessedMessageStore
    participant Handler as MessageHandler
    Broker->>Consumer: deliver(msg-123)
    Consumer->>Store: tryMarkProcessed(msg-123)
    Store-->>Consumer: true
    Consumer->>Handler: process(msg-123)
    Consumer-->>Broker: ack
    Broker->>Consumer: redeliver(msg-123)
    Consumer->>Store: tryMarkProcessed(msg-123)
    Store-->>Consumer: false
    Consumer-->>Broker: ack, duplicate ignored
```

In production, record the message ID in the same transaction as the business update, with a cleanup policy.

## Related Patterns

- **Event Bus** is a common source of duplicate deliveries.
- **Saga** compensations and retries depend on idempotent steps.
- **Process Manager** may receive the same event more than once.
- **Outbox Pattern** improves reliable publishing but does not remove duplicates.
