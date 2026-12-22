# Layered Architecture Pattern

> This pattern is an architectural pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Organize an application into horizontal layers where each layer has a specific responsibility and depends only on the layer directly below it. Common layers are presentation, business, and data access.

## Problem

When UI, business rules, and persistence code are mixed together, changes ripple across the codebase. A change in the database schema forces changes in the UI, and business logic becomes hard to test or reuse independently.

Layered architecture isolates each concern so that a layer can be replaced or tested without rewriting the whole system.

## When to Use

- When the application is a traditional enterprise system with clear separation between UI, logic, and storage.
- When the team wants a simple, well-understood structure.
- When different layers are developed by different teams.
- When you need to swap a persistence technology without touching business rules.

## When Not to Use

- When the application is very small and layers add only boilerplate.
- When cross-cutting concerns would leak through every layer.
- When high performance requires skipping layers, as in low-latency systems.
- When independent deployment of components is required.

## Pros

1. Clear separation of concerns.
2. Easier testing of business logic in isolation.
3. Layers can be replaced independently.
4. Widely understood with a low learning curve.
5. Supports parallel development across teams.

## Cons

1. Changes often cascade through multiple layers.
2. Additional mapping and boilerplate code.
3. Can lead to the "sinkhole" anti-pattern where layers simply pass data through.
4. Tight coupling to the layer below can hinder independent deployment.

## Structure

```mermaid
flowchart TD
    P["Presentation Layer"] --> B["Business Layer"]
    B --> D["Data Access Layer"]
    D --> DB[("Database")]
    P -.->|"DTOs"| B
    B -.->|"Entities"| D
```

```mermaid
sequenceDiagram
    participant UI as Presentation
    participant BL as Business Layer
    participant DA as Data Access Layer
    participant DB as Database
    UI->>BL: placeOrder(orderId, quantity)
    BL->>BL: validate and calculate total
    BL->>DA: save(order)
    DA->>DB: insert order
    DB-->>DA: success
    DA-->>BL: persisted
    BL-->>UI: order confirmation
```

## Example (Java)

### Presentation Layer

```java
public class OrderController {
    private final OrderService service;

    public OrderController(OrderService service) {
        this.service = service;
    }

    public String placeOrder(String orderId, int quantity) {
        service.placeOrder(orderId, quantity);
        return "Order " + orderId + " placed";
    }
}
```

### Business Layer

```java
public class OrderService {
    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    public void placeOrder(String orderId, int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive");
        }
        repository.save(new Order(orderId, quantity));
    }
}
```

### Data Access Layer

```java
public interface OrderRepository {
    void save(Order order);
}

public class InMemoryOrderRepository implements OrderRepository {
    private final Map<String, Order> store = new HashMap<>();

    @Override
    public void save(Order order) {
        store.put(order.getId(), order);
    }
}
```

## Related Patterns

- **Facade** is often used to expose a layer through a single entry point.
- **Data Transfer Object** moves data between layers without exposing internal entities.
- **Hexagonal Architecture** and **Clean Architecture** build on layers by inverting dependencies so the domain does not depend on infrastructure.
- **MVC** can be seen as a layered organization for the presentation concern.
- **Service Layer** organizes business logic within the business layer.
