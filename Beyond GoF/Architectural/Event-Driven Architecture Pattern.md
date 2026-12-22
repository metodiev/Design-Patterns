# Event-Driven Architecture Pattern

> This pattern is an architectural pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Decouple producers from consumers by communicating through events. A producer publishes a fact about something that happened, and one or more consumers react asynchronously without the producer knowing who listens.

## Problem

When components call each other synchronously, adding a new reaction to an existing action requires modifying the caller, and a slow or failing dependency can block the entire request. Systems also need to react to changes reliably and scale consumers independently.

## When to Use

- When several components must react to the same business event.
- When workloads are asynchronous and can be processed later.
- When producers and consumers must scale independently.
- When you need to integrate loosely coupled systems or microservices.

## When Not to Use

- When the workflow requires an immediate, strongly consistent response.
- When debugging simplicity matters more than decoupling.
- When the team lacks experience with messaging and eventual consistency.
- When event ordering or delivery guarantees are difficult and strictly required.

## Pros

1. Strong decoupling between producers and consumers.
2. Consumers can be added without changing producers.
3. Enables asynchronous processing and independent scaling.
4. Improves resilience when a consumer is temporarily unavailable.
5. Supports event sourcing, sagas, and CQRS.

## Cons

1. Eventual consistency complicates user experience and testing.
2. Debugging and tracing span multiple hops and logs.
3. Duplicate, out-of-order, or lost events must be handled.
4. Message broker infrastructure adds operational overhead.

## Structure

```mermaid
flowchart LR
    P1["Order Service"] -->|"OrderPlaced"| B["Event Broker"]
    P2["Payment Service"] -->|"PaymentConfirmed"| B
    B -->|"OrderPlaced"| N["Notification Service"]
    B -->|"OrderPlaced"| I["Inventory Service"]
    B -->|"PaymentConfirmed"| A["Analytics Service"]
```

```mermaid
sequenceDiagram
    participant Producer as Order Service
    participant Broker as Event Broker
    participant Consumer as Notification Service
    Producer->>Broker: publish OrderPlaced
    Broker-->>Producer: acknowledged
    Broker->>Consumer: deliver OrderPlaced
    Consumer->>Consumer: send confirmation email
    Consumer-->>Broker: ack
```

## Example (Java)

```java
public record OrderPlaced(String orderId, int quantity) {}

public interface EventPublisher {
    void publish(Object event);
}
```

```java
import java.util.*;

public class InMemoryEventBus implements EventPublisher {
    private final Map<Class<?>, List<Consumer<Object>>> handlers = new HashMap<>();

    public <T> void subscribe(Class<T> type, Consumer<T> handler) {
        handlers.computeIfAbsent(type, k -> new ArrayList<>())
                .add(event -> handler.accept(type.cast(event)));
    }

    @Override
    public void publish(Object event) {
        handlers.getOrDefault(event.getClass(), List.of()).forEach(h -> h.accept(event));
    }
}
```

```java
public class OrderService {
    private final EventPublisher publisher;

    public OrderService(EventPublisher publisher) {
        this.publisher = publisher;
    }

    public void placeOrder(String orderId, int quantity) {
        publisher.publish(new OrderPlaced(orderId, quantity));
    }
}
```

```java
EventPublisher bus = new InMemoryEventBus();
((InMemoryEventBus) bus).subscribe(OrderPlaced.class,
        event -> System.out.println("Notify: " + event.orderId()));
new OrderService(bus).placeOrder("ORD-1", 2);
```

## Related Patterns

- **Observer** is the in-process foundation for event notification.
- **Publish-Subscribe** generalizes observer across distributed components.
- **Broker** mediates message routing and delivery between participants.
- **Event Sourcing**, **CQRS**, and **Saga** build on events for state, queries, and distributed transactions.
- **Microservices** frequently use events for integration between services.
- **Mediator** centralizes communication between components that would otherwise interact directly.
