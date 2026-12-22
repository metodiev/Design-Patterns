# Domain Model Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Build an object model of the business domain that incorporates both data and behavior, so that business rules live inside the objects that own them.

## Problem

Transaction Scripts spread business rules across procedures. As rules multiply, the same conditions are duplicated, inconsistencies appear, and changes become risky. A Domain Model captures entities, value objects, and their relationships, encapsulating rules through methods and invariants rather than scattering them in scripts.

## When to Use

- When business logic is complex with many interacting rules.
- When rules are shared across multiple use cases.
- When invariants must always hold for an entity.

## When Not to Use

- When the application is simple CRUD with little logic.
- When behavior is trivial and a Transaction Script is clearer.
- When the team cannot afford the learning and maintenance cost.
- When deadlines demand the simplest working solution.

## Pros

1. Encapsulates business rules with the data they govern.
2. Reduces duplication and inconsistency.
3. Supports polymorphism for complex conditional logic.
4. Makes the domain language explicit in code.

## Cons

1. Requires careful design and domain knowledge.
2. Mapping to a relational database needs Data Mapper and repositories.
3. Loading related objects requires lazy loading or careful queries.

## Structure

```mermaid
classDiagram
    class Order {
        -String id
        -List lines
        -Money total
        +addLine(Product product, int quantity) void
        +total() Money
    }
    class OrderLine {
        -Product product
        -int quantity
        +subtotal() Money
    }
    class Product {
        -String sku
        -Money price
    }
    class Money {
        -BigDecimal amount
        -String currency
        +add(Money other) Money
    }
    Order "1" *-- "*" OrderLine : contains
    OrderLine --> Product : refers to
    Order --> Money : uses
```

```mermaid
sequenceDiagram
    participant Service as OrderService
    participant Order
    participant Line as OrderLine
    participant Repo as OrderRepository
    Service->>Repo: findById("O-1")
    Repo-->>Service: Order
    Service->>Order: addLine(product, 2)
    Order->>Line: new OrderLine(product, 2)
    Order->>Order: recalculate total
    Service->>Repo: save(order)
    Repo-->>Service: saved
```

## Code Example (Java)

### Domain Entities and Value Object

```java
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

public class Order {
    private final String id;
    private final List<OrderLine> lines = new ArrayList<>();

    public Order(String id) {
        this.id = id;
    }

    public void addLine(Product product, int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive");
        }
        lines.add(new OrderLine(product, quantity));
    }

    public Money total() {
        return lines.stream()
                .map(OrderLine::subtotal)
                .reduce(Money.zero("USD"), Money::add);
    }
}

public record OrderLine(Product product, int quantity) {
    public Money subtotal() {
        return product.price().multiply(quantity);
    }
}

public record Product(String sku, Money price) {
}

public record Money(BigDecimal amount, String currency) {
    public Money add(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("Currency mismatch");
        }
        return new Money(amount.add(other.amount), currency);
    }

    public Money multiply(int factor) {
        return new Money(amount.multiply(BigDecimal.valueOf(factor)), currency);
    }

    public static Money zero(String currency) {
        return new Money(BigDecimal.ZERO, currency);
    }
}
```

## Related Patterns

- **Transaction Script** is the simpler alternative for straightforward logic.
- **Data Mapper** moves domain objects to and from the database.
- **Repository** provides aggregate access to domain objects.
- **Value Object** models immutable concepts such as Money and Quantity.
- **Entity** represents objects with identity and lifecycle.
