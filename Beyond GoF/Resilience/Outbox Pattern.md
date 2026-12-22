# Outbox Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Guarantee that database changes and published messages stay consistent by storing outgoing messages in an outbox table within the same database transaction.

## Problem

A service often needs to update its database and publish an event. Writing to the database and sending the message to a broker are two separate operations. If one succeeds and the other fails, the system becomes inconsistent: the change exists without an event, or an event is published without the change. Distributed transactions across the two are often impractical.

The outbox pattern solves this by writing the event to a database table in the same transaction as the business data, then relaying the table's entries to the broker.

## When to Use

- When a service must publish events reliably after a database write.
- When the database and message broker cannot share a transaction.
- When at-least-once delivery is acceptable with idempotent consumers.
- When using event-driven or microservice integration.

## When Not to Use

- When there is no database involved or no need to publish events.
- When the broker provides atomic transactions with the database, which is rare.
- When exactly-once delivery without duplicates is required; outbox still needs idempotency.
- When the operational complexity of a relay process is too high.

## Pros

1. Atomically couples data changes and message publication.
2. Eliminates lost events caused by broker outages at commit time.
3. Works with any database and any message broker.
4. Enables reliable at-least-once delivery.

## Cons

1. Requires an outbox table and a relay process.
2. Messages can be delivered more than once.
3. Adds latency between commit and publication.
4. Requires cleanup of processed outbox records.

## Structure

```mermaid
flowchart LR
    Service["Service"] -->|"single transaction"| DB["Database"]
    DB --> Business["Business table"]
    DB --> Outbox["Outbox table"]
    Relay["Message relay"] -->|"poll pending rows"| Outbox
    Relay -->|"publish"| Broker["Message broker"]
    Broker --> Consumer["Consumers"]
```

```mermaid
sequenceDiagram
    participant Service
    participant DB as Database
    participant Relay as MessageRelay
    participant Broker as MessageBroker
    Service->>DB: begin transaction
    Service->>DB: update business data
    Service->>DB: insert outbox message
    Service->>DB: commit
    Relay->>DB: read pending outbox rows
    DB-->>Relay: messages
    Relay->>Broker: publish(message)
    Broker-->>Relay: ack
    Relay->>DB: mark message as sent
```

## Example (Java)

```java
import java.util.ArrayList;
import java.util.List;

public class OutboxService {
    private final List<String> outbox = new ArrayList<>();

    public void placeOrder(String orderId, String event) {
        // Both writes occur in one database transaction in real code.
        saveOrder(orderId);
        outbox.add(event);
    }

    public List<String> pendingMessages() {
        return List.copyOf(outbox);
    }

    public void markSent(String event) {
        outbox.remove(event);
    }

    private void saveOrder(String orderId) {
        System.out.println("saved order " + orderId);
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        OutboxService service = new OutboxService();
        service.placeOrder("order-42", "OrderPlaced:order-42");

        for (String message : service.pendingMessages()) {
            System.out.println("publishing " + message);
            service.markSent(message);
        }
    }
}
```

Relays poll the outbox table or capture database log changes. Consumers must be idempotent because the relay can deliver duplicates if it crashes after publishing but before marking a row as sent.

## Related Patterns

- **Transactional Outbox** is another name for this pattern.
- **Idempotent Consumer** handles duplicate messages delivered by the relay.
- **Event Sourcing** stores state changes as events; Outbox reliably publishes them.
- **Compensating Transaction** and **Saga** rely on reliable event publication.
- **Queue-Based Load Leveling** can be the delivery mechanism for outbox messages.
- **Publisher-Subscriber** is the integration style the relay feeds.
