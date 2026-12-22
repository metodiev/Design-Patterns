# Value Object Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Represent a small, immutable domain value whose equality is based on its attributes rather than on an identity.

## Problem

Using primitives for domain concepts such as money, email addresses, or date ranges allows invalid values to spread through the code. It also loses type safety and makes behavior hard to find. A Value Object wraps related attributes, validates them at construction, and is immutable, so two instances with the same values are considered equal.

## When to Use

- For concepts such as Money, Email, Address, DateRange, or Quantity.
- When values are shared, compared by value, and passed between objects.
- When validation must be enforced whenever a value is created.
- When side effects and accidental mutation must be impossible.

## When Not to Use

- When the concept has an identity and a lifecycle; use an Entity instead.
- When every attribute changes independently and identity matters.
- When a simple primitive is sufficient and carries no validation or behavior.
- When pervasive immutability would cause measurable allocation pressure.

## Pros

1. Provides strong type safety and self-documenting domain terms.
2. Enforces validation at construction time.
3. Eliminates aliasing and mutation bugs through immutability.
4. Simplifies equality, hashing, and safe sharing across threads.

## Cons

1. Adds more classes and factory methods.
2. Persistence and ORM mapping can require extra converters.
3. Values must often be recreated when one attribute changes.
4. Serialization formats and API contracts need explicit handling.

## Structure

```mermaid
classDiagram
    class Money {
        <<immutable>>
        -BigDecimal amount
        -String currency
        +of(long amount, String currency) Money
        +add(Money other) Money
        +equals(Object o) boolean
        +hashCode() int
    }
    class Order {
        -Money total
        +total() Money
    }
    Order *-- Money : contains
```

```mermaid
sequenceDiagram
    participant Client
    participant Money
    participant Order
    Client->>Money: Money.of(10, "USD")
    Money-->>Client: Money(10 USD)
    Client->>Money: add(Money.of(5, "USD"))
    Money-->>Client: Money(15 USD)
    Client->>Order: new Order(total)
    Order-->>Client: order with immutable total
```

## Code Example (Java)

```java
import java.math.BigDecimal;
import java.util.Objects;

public final class Money {
    private final BigDecimal amount;
    private final String currency;

    private Money(BigDecimal amount, String currency) {
        this.amount = amount;
        this.currency = currency;
    }

    public static Money of(long amount, String currency) {
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("Currency is required");
        }
        return new Money(BigDecimal.valueOf(amount), currency);
    }

    public Money add(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("Currency mismatch");
        }
        return new Money(amount.add(other.amount), currency);
    }

    public BigDecimal amount() {
        return amount;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) {
            return true;
        }
        if (!(o instanceof Money money)) {
            return false;
        }
        return amount.compareTo(money.amount) == 0
                && currency.equals(money.currency);
    }

    @Override
    public int hashCode() {
        return Objects.hash(amount.stripTrailingZeros(), currency);
    }
}
```

### Usage

```java
Money total = Money.of(10, "USD").add(Money.of(5, "USD"));
Order order = new Order(total);
Money copy = Money.of(15, "USD");
System.out.println(total.equals(copy)); // true
```

## Related Patterns

- **Entity** is the counterpart that has identity and mutable state.
- **Domain Model** uses Value Objects to express domain concepts.
- **Data Transfer Object** also carries data, but is a transport structure, not a domain value.
- **Data Mapper** maps Value Objects to and from database columns.
- **Builder** can simplify construction of complex Value Objects.
