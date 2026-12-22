# Event Sourcing Pattern

> This pattern is an architectural/distributed pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Persist the state of an aggregate as a sequence of domain events instead of storing only its current state. The current state is reconstructed by replaying the events.

## Problem

Traditional persistence stores only the latest state of an entity. This loses history: you cannot easily answer how the entity reached its current state, rebuild past views, or audit changes. Concurrent updates may also overwrite each other.

Event Sourcing stores every state change as an immutable event. Events are the source of truth; current state is a projection of those events.

```mermaid
flowchart LR
    A["Command"] --> B["Aggregate"]
    B --> C["Append domain events"]
    C --> D["Event Store"]
    D --> E["Replay events"]
    E --> F["Rebuild aggregate state"]
    D --> G["Projections / Read Models"]
```

## When to Use

- When you need a complete audit log or history of changes.
- When you need to rebuild read models or views from historical data.
- When domain events are valuable business artifacts.
- When combined with **CQRS** for scalable read models.
- When you need temporality: "what did the system know at time T?"

## When Not to Use

- When a simple CRUD model with current-state persistence is sufficient.
- When the team cannot handle eventual consistency and event versioning.
- When event volume is very high and snapshots/projections are not planned.
- When strict immediate consistency is required everywhere.

## Pros

1. Complete audit trail by design.
2. Can rebuild any projection from events.
3. Naturally supports CQRS and event-driven integration.
4. Avoids lost updates through append-only event streams.
5. Domain events become a shared business language.

## Cons

1. Event schema evolution and versioning are challenging.
2. Reading current state requires replay or snapshots.
3. Eventual consistency must be handled.
4. Deleting or correcting data requires careful event design (for example, compensating events).

## Structure

```mermaid
classDiagram
    class DomainEvent {
        <<interface>>
        +orderId() String
    }
    class OrderCreated {
        +String orderId
        +String customerId
    }
    class ItemAdded {
        +String orderId
        +String productId
    }
    class EventStore {
        -Map events
        +append(String orderId, DomainEvent event) void
        +load(String orderId) Order
    }
    class Order {
        -String orderId
        -String customerId
        -int itemCount
        +apply(DomainEvent event) void
        +getItemCount() int
    }
    DomainEvent <|.. OrderCreated
    DomainEvent <|.. ItemAdded
    EventStore --> DomainEvent : stores
    EventStore ..> Order : rebuilds
    Order ..> DomainEvent : applies
```

```mermaid
sequenceDiagram
    participant Client
    participant Service as OrderService
    participant Aggregate as Order
    participant Store as EventStore
    participant Projection as OrderProjection
    Client->>Service: addItem(orderId, productId)
    Service->>Store: load(orderId)
    Store-->>Service: Order rebuilt from events
    Service->>Aggregate: addItem(productId)
    Aggregate-->>Service: ItemAdded event
    Service->>Store: append(orderId, ItemAdded)
    Store->>Projection: notify/apply(ItemAdded)
    Service-->>Client: accepted
```

## Code Example (Java)

### Events

```java
public interface DomainEvent {
    String orderId();
}

public record OrderCreated(String orderId, String customerId) implements DomainEvent {
}

public record ItemAdded(String orderId, String productId) implements DomainEvent {
}
```

### Aggregate

```java
public class Order {
    private final String orderId;
    private String customerId;
    private int itemCount;

    public Order(String orderId) {
        this.orderId = orderId;
    }

    public void apply(DomainEvent event) {
        if (event instanceof OrderCreated created) {
            this.customerId = created.customerId();
        } else if (event instanceof ItemAdded) {
            this.itemCount++;
        } else {
            throw new IllegalArgumentException("Unknown event: " + event);
        }
    }

    public int getItemCount() {
        return itemCount;
    }

    public String getCustomerId() {
        return customerId;
    }
}
```

### Event Store

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class EventStore {
    private final Map<String, List<DomainEvent>> streams = new HashMap<>();

    public void append(String orderId, DomainEvent event) {
        streams.computeIfAbsent(orderId, key -> new ArrayList<>()).add(event);
    }

    public Order load(String orderId) {
        Order order = new Order(orderId);
        for (DomainEvent event : streams.getOrDefault(orderId, List.of())) {
            order.apply(event);
        }
        return order;
    }

    public List<DomainEvent> events(String orderId) {
        return List.copyOf(streams.getOrDefault(orderId, List.of()));
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        EventStore store = new EventStore();

        store.append("order-1", new OrderCreated("order-1", "customer-42"));
        store.append("order-1", new ItemAdded("order-1", "laptop"));

        Order order = store.load("order-1");
        System.out.println("Customer: " + order.getCustomerId());
        System.out.println("Items: " + order.getItemCount());
        System.out.println("Event history: " + store.events("order-1"));
    }
}
```

## Practical Guidance

- Version events and provide upcasters for older versions.
- Take **snapshots** periodically to avoid replaying very long streams.
- Keep events immutable and past-tense (`OrderCreated`, `PaymentRefunded`).
- Feed projections and integrations from the event stream.
- Combine with **CQRS** for read models optimized for queries.

## Related Patterns

- **CQRS** separates the write model (event stream) from read projections.
- **Memento** stores state snapshots; Event Sourcing stores state transitions and can use snapshots as an optimization.
- **Observer** notifies subscribers when events are appended.
- **Command** represents the requests that produce events.
- **Saga** can be implemented using choreographed events.
- **Repository** can be adapted to load aggregates from an event store.
