# Hexagonal Architecture Pattern

> This pattern is an architectural pattern, not one of the original Gang of Four (GoF) 23 patterns. It is also known as the Ports and Adapters pattern.

## Intent

Place the application logic at the center of the design and isolate it from external concerns such as databases, web frameworks, messaging systems, and user interfaces. The application communicates with the outside world only through **ports** (interfaces) and **adapters** (implementations that plug into those ports).

## Problem

Business logic that directly depends on frameworks, databases, or transport protocols becomes hard to test and expensive to change. Swapping a database or adding a new delivery mechanism requires modifying the core logic, and tests require real infrastructure or heavy mocking.

Hexagonal Architecture inverts these dependencies: the core defines what it needs, and adapters fulfill those needs from the outside.

## When to Use

- When the application must be driven by multiple channels such as HTTP, CLI, or messaging.
- When you want to test business logic without a database or web server.
- When an application must support multiple persistence technologies.
- When long-term maintainability and isolation of the domain are priorities.

## When Not to Use

- When the application is a short-lived script or prototype.
- When the core logic is trivial and port/adapter overhead outweighs the benefit.
- When the team is unlikely to maintain the discipline of keeping the core isolated.

## Pros

1. Core logic is independent of frameworks and infrastructure.
2. Tests run fast with in-memory adapters.
3. Adding new input or output channels requires no core changes.
4. Clear boundaries make the codebase easier to reason about.
5. Supports dependency inversion and domain-driven design.

## Cons

1. More interfaces and adapter classes to write.
2. Can be overkill for simple CRUD applications.
3. Requires discipline to prevent infrastructure details leaking into the core.
4. Mapping between domain objects and transport or persistence models adds code.

## Structure

```mermaid
flowchart LR
    subgraph Core["Application Core"]
        InPort["Input Port"]
        UseCase["Use Cases and Domain Model"]
        OutPort["Output Port"]
        InPort --> UseCase
        UseCase --> OutPort
    end
    REST["REST Adapter"] --> InPort
    CLI["CLI Adapter"] --> InPort
    OutPort --> DB["JPA Adapter"]
    OutPort --> MQ["Messaging Adapter"]
```

```mermaid
sequenceDiagram
    participant Client as REST Client
    participant Adapter as REST Adapter
    participant UseCase as PlaceOrderUseCase
    participant Port as OrderRepository Port
    participant Repo as JpaOrderRepository
    Client->>Adapter: POST /orders
    Adapter->>UseCase: placeOrder(request)
    UseCase->>Port: save(order)
    Port->>Repo: save(order)
    Repo-->>UseCase: saved order
    UseCase-->>Adapter: order id
    Adapter-->>Client: 201 Created
```

## Example (Java)

### Port and Use Case

```java
public interface OrderRepository {
    void save(Order order);
}
```

```java
public class PlaceOrderUseCase {
    private final OrderRepository repository;

    public PlaceOrderUseCase(OrderRepository repository) {
        this.repository = repository;
    }

    public String placeOrder(String orderId, int quantity) {
        Order order = new Order(orderId, quantity);
        repository.save(order);
        return order.getId();
    }
}
```

### Adapters

```java
public class InMemoryOrderRepository implements OrderRepository {
    private final Map<String, Order> store = new HashMap<>();

    @Override
    public void save(Order order) {
        store.put(order.getId(), order);
    }
}
```

```java
public class RestOrderAdapter {
    private final PlaceOrderUseCase useCase;

    public RestOrderAdapter(PlaceOrderUseCase useCase) {
        this.useCase = useCase;
    }

    public String handlePost(String orderId, int quantity) {
        return useCase.placeOrder(orderId, quantity);
    }
}
```

## Related Patterns

- **Layered Architecture** also separates concerns, but Hexagonal inverts dependencies so the domain depends on abstractions.
- **Clean Architecture** applies the same idea with concentric layers and a dependency rule.
- **Dependency Injection** supplies adapters to the core at construction time.
- **Adapter** and **Facade** are used to translate between external contracts and ports.
- **Repository** is a natural outbound port for persistence.
