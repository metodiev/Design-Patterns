# Event Bus Pattern

> This pattern is a distributed integration pattern for event-driven architectures, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Provide a shared publish-subscribe channel that lets producers emit events without knowing which consumers will react.

## Problem

Point-to-point calls create tight coupling: a producer must know every consumer, a new consumer requires changes to the producer, and slow or failing consumers can delay the producer. As the number of services grows, the number of direct connections grows quadratically.

## When to Use

- When multiple consumers need to react to the same event.
- When producers and consumers must be deployed independently.
- When events represent facts about something that already happened.
- When you need buffering or fan-out between services.

## When Not to Use

- When a simple request-response call is clearer and sufficient.
- When the caller needs an immediate result from the receiver.
- When the team cannot operate the messaging infrastructure.
- When strict ordering or exactly-once delivery is required without additional mechanisms.

## Pros

1. Decouples producers from consumers in time and knowledge.
2. New consumers can subscribe without changing producers.
3. Supports fan-out, buffering, and asynchronous processing.
4. Enables event-driven workflows across services.

## Cons

1. Flow of control is harder to trace and debug.
2. Delivery is usually at-least-once, so consumers should be idempotent.
3. Event schemas become a compatibility contract that needs governance.
4. Requires message broker infrastructure and operational expertise.

## Structure

```mermaid
classDiagram
    class EventBus {
        <<interface>>
        +publish(String topic, Event event) void
        +subscribe(String topic, EventHandler handler) void
    }
    class Event {
        +String id
        +String type
        +String payload
    }
    class EventHandler {
        <<interface>>
        +handle(Event event) void
    }
    class OrderService {
        -EventBus bus
        +createOrder(String orderId) void
    }
    class NotificationService {
        +handle(Event event) void
    }
    class BillingService {
        +handle(Event event) void
    }
    OrderService --> EventBus : publishes
    EventBus --> EventHandler : dispatches
    EventHandler <|.. NotificationService
    EventHandler <|.. BillingService
    EventBus ..> Event : carries
```

```mermaid
sequenceDiagram
    participant Order as Order Service
    participant Bus as Event Bus
    participant Billing as Billing Service
    participant Notification as Notification Service
    Order->>Bus: publish(OrderCreated)
    Bus-->>Bus: persist and route
    Bus->>Billing: deliver(OrderCreated)
    Bus->>Notification: deliver(OrderCreated)
    alt billing fails
        Billing-->>Bus: nack
        Bus->>Billing: redeliver(OrderCreated)
    else billing succeeds
        Billing-->>Bus: ack
    end
    Notification-->>Bus: ack
```

## Example (Java)

A minimal in-memory bus illustrates the core idea. Production systems use brokers such as Kafka or RabbitMQ with persistence, retries, and dead-letter queues.

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public record Event(String id, String type, String payload) {
}

public interface EventHandler {
    void handle(Event event);
}

public class InMemoryEventBus {
    private final Map<String, List<EventHandler>> handlers = new HashMap<>();

    public void subscribe(String topic, EventHandler handler) {
        handlers.computeIfAbsent(topic, key -> new ArrayList<>()).add(handler);
    }

    public void publish(String topic, Event event) {
        for (EventHandler handler : handlers.getOrDefault(topic, List.of())) {
            handler.handle(event);
        }
    }
}
```

## Related Patterns

- **Publish-Subscribe** is the general messaging pattern behind an event bus.
- **Observer** is the in-process analogue.
- **Mediator** centralizes communication between components.
- **Idempotent Consumer** makes duplicate deliveries safe.
- **Saga** and **Process Manager** coordinate workflows over events.
- **Event Sourcing** persists events that can also be published on the bus.
- **Outbox Pattern** publishes events reliably from a database transaction.
