# Database per Service Pattern

> This pattern is a distributed data management pattern for microservices, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Keep each microservice's data private to that service by giving it its own database. Other services access the data only through the owning service's API or published events.

## Problem

When multiple services share one database, they become tightly coupled to the same schema. A change made by one team can break another service, and the database becomes a single point of contention for scaling, deployment, and availability. Shared tables also blur ownership and make it hard to choose the right storage technology for each workload.

## When to Use

- When services must be deployed and scaled independently.
- When different services have different data models or storage needs.
- When team ownership boundaries must be reflected in data ownership.
- When you are building a microservices architecture and can accept eventual consistency.

## When Not to Use

- When the system is a small monolith or modular monolith where one database is simpler.
- When many use cases require immediate, cross-domain ACID transactions.
- When the operational cost of managing many databases outweighs the benefits.
- When reporting needs can be met with a shared read replica or read model instead.

## Pros

1. Services are loosely coupled and can evolve their schemas independently.
2. Each service can pick the database technology that fits its workload.
3. Failures are isolated; one database outage does not affect all services.
4. Ownership is clear and scales with team boundaries.

## Cons

1. Cross-service queries and transactions become harder.
2. Data consistency is eventual and must be designed for.
3. More databases increase operational and backup complexity.
4. Joins across services must be replaced by API calls, events, or read models.

## Structure

```mermaid
classDiagram
    class OrderService {
        -OrderRepository repository
        +placeOrder(String orderId) Order
        +getOrder(String orderId) Order
    }
    class OrderRepository {
        <<interface>>
        +save(Order order) void
        +findById(String orderId) Order
    }
    class OrderDatabase {
        -String connectionString
    }
    class InventoryService {
        +reserve(String orderId) boolean
    }
    class InventoryDatabase {
        -String connectionString
    }
    OrderService --> OrderRepository : owns
    OrderRepository --> OrderDatabase : reads and writes
    OrderService --> InventoryService : calls API
    InventoryService --> InventoryDatabase : reads and writes
```

```mermaid
flowchart LR
    Order["Order Service"] --> OrderDb[("order_db")]
    Inventory["Inventory Service"] --> InventoryDb[("inventory_db")]
    Payment["Payment Service"] --> PaymentDb[("payment_db")]
    Order -->|"reserve via API"| Inventory
    Order -->|"charge via API"| Payment
    Inventory -.->|"InventoryReserved event"| Order
```

## Example (Java)

```java
public interface OrderRepository {
    void save(Order order);
    Order findById(String orderId);
}

public class OrderService {
    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    public Order placeOrder(String orderId, String customerId) {
        Order order = new Order(orderId, customerId);
        repository.save(order);
        return order;
    }
}
```

A cross-service operation is handled through APIs and events rather than a shared transaction:

```mermaid
sequenceDiagram
    participant Client
    participant Order as Order Service
    participant Inventory as Inventory Service
    participant Payment as Payment Service
    Client->>Order: placeOrder(orderId)
    Order->>Inventory: reserve(orderId)
    Inventory-->>Order: reserved
    Order->>Payment: charge(orderId)
    Payment-->>Order: charged
    Order-->>Client: order accepted
```

## Related Patterns

- **Saga** coordinates business transactions across service-owned databases.
- **CQRS** and **Event Sourcing** offer alternatives to cross-service joins.
- **Shared Database** is the opposite approach and is usually an anti-pattern in microservices.
- **Event Bus** and **Idempotent Consumer** support reliable event-based integration.
