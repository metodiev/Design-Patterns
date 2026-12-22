# Clean Architecture Pattern

> This pattern is an architectural pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Organize an application into concentric layers with a strict **dependency rule**: source code dependencies point only inward, toward higher-level policies. Entities at the center remain untouched by frameworks, databases, and delivery mechanisms.

## Problem

Frameworks and databases are chosen early and are hard to replace. When business rules depend on framework classes, tests need infrastructure, and a library upgrade can break domain logic. Teams need a structure that keeps core business rules stable while technology choices evolve.

## When to Use

- When the application has significant, long-lived business rules.
- When you expect frameworks or databases to change over time.
- When you want fast unit tests of the domain without infrastructure.
- When multiple teams or delivery channels share the same core logic.

## When Not to Use

- When the application is a small CRUD service or prototype.
- When there is almost no domain logic beyond data mapping.
- When the team cannot enforce the dependency rule through reviews or tooling.

## Pros

1. Business rules are independent of frameworks and delivery details.
2. Tests of use cases and entities are fast and reliable.
3. Frameworks and databases can be swapped at the edges.
4. Clear boundaries improve readability and onboarding.
5. Supports dependency inversion and SOLID principles.

## Cons

1. Many layers, interfaces, and mapping classes add boilerplate.
2. Boundaries can be over-engineered for simple features.
3. Requires discipline to keep dependencies pointing inward.
4. Existing frameworks often resist or complicate the pattern.

## Structure

```mermaid
flowchart TB
    subgraph Driving["Driving Side - Controllers and Presenters"]
        Web["Web Controller"]
        CLI["CLI Handler"]
    end
    subgraph Centrum["Application Core"]
        UC["Use Cases"]
        Ent["Entities"]
    end
    subgraph Driven["Driven Side - Gateways and Databases"]
        GW["Repository Gateway"]
        DB["Database"]
    end
    Web --> UC
    CLI --> UC
    UC --> Ent
    UC --> GW
    GW --> DB
```

```mermaid
sequenceDiagram
    participant Controller
    participant UseCase as CreateOrderUseCase
    participant Gateway as OrderGateway
    participant Database
    Controller->>UseCase: execute(command)
    UseCase->>UseCase: apply business rules
    UseCase->>Gateway: save(order)
    Gateway->>Database: persist
    Database-->>Gateway: ok
    Gateway-->>UseCase: order id
    UseCase-->>Controller: response
```

## Example (Java)

```java
public record Order(String id, int quantity) {}
```

```java
public interface OrderGateway {
    void save(Order order);
}
```

```java
public class CreateOrderUseCase {
    private final OrderGateway gateway;

    public CreateOrderUseCase(OrderGateway gateway) {
        this.gateway = gateway;
    }

    public String execute(String id, int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive");
        }
        Order order = new Order(id, quantity);
        gateway.save(order);
        return order.id();
    }
}
```

```java
public class InMemoryOrderGateway implements OrderGateway {
    private final Map<String, Order> store = new HashMap<>();

    @Override
    public void save(Order order) {
        store.put(order.id(), order);
    }
}
```

```java
public class OrderController {
    private final CreateOrderUseCase useCase;

    public OrderController(CreateOrderUseCase useCase) {
        this.useCase = useCase;
    }

    public String create(String id, int quantity) {
        return useCase.execute(id, quantity);
    }
}
```

## Related Patterns

- **Hexagonal Architecture** expresses the same isolation through ports and adapters.
- **Layered Architecture** separates concerns but typically permits dependencies on lower technical layers.
- **Dependency Inversion Principle** is the foundation of the dependency rule.
- **Repository** and **Use Case** structure persistence and application logic at layer boundaries.
- **Dependency Injection** wires implementations at the outermost layer.
