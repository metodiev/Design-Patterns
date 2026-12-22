# Specification Pattern

> This pattern is not one of the original Gang of Four (GoF) 23 patterns. It is a domain-modeling pattern for expressing and combining business rules.

## Intent

Represent a business rule or predicate as an object that can be evaluated, composed with other rules, and reused across the application.

## Problem

Complex validation or filtering rules often become nested conditionals scattered across services, controllers, and queries. The Specification pattern turns each rule into an object that can be evaluated and combined with AND, OR, and NOT.

## When to Use

- When business rules must be reused or combined dynamically.
- When filtering or validation logic is complex and changes often.
- When rules must be testable without persistence or UI.

## When Not to Use

- When a simple, single-use boolean expression is sufficient.
- When rules must execute in a database query and cannot be translated safely.
- When performance is critical or abstraction would be introduced without real reuse.

## Pros

1. Encapsulates rules in named, testable objects.
2. Composes rules with AND, OR, and NOT.
3. Removes duplicated conditionals from clients.
4. Keeps domain logic independent of UI and persistence.

## Cons

1. Adds classes for simple conditions.
2. Translating rules to SQL adds complexity.
3. Deeply nested specifications are hard to inspect.
4. Can be over-engineered without reuse.

## Structure

```mermaid
classDiagram
    class Specification {
        <<interface>>
        +isSatisfiedBy(Customer candidate) boolean
        +and(Specification other) Specification
        +or(Specification other) Specification
        +not() Specification
    }
    class AdultSpecification {
        -int minAge
        +isSatisfiedBy(Customer candidate) boolean
    }
    class LicensedSpecification {
        +isSatisfiedBy(Customer candidate) boolean
    }
    class Client
    Specification <|.. AdultSpecification
    Specification <|.. LicensedSpecification
    Client --> Specification : composes
```

```mermaid
sequenceDiagram
    participant Client
    participant Adult as AdultSpecification
    participant Licensed as LicensedSpecification
    participant Composite as AndSpecification
    Client->>Adult: and(new LicensedSpecification())
    Adult->>Composite: new AndSpecification(this, other)
    Composite-->>Client: Specification
    Client->>Composite: isSatisfiedBy(customer)
    Composite->>Adult: isSatisfiedBy(customer)
    Adult-->>Composite: true
    Composite->>Licensed: isSatisfiedBy(customer)
    Licensed-->>Composite: true
    Composite-->>Client: true
```

## Code Example (Java)

### Specification and Rules

```java
public interface Specification<T> {
    boolean isSatisfiedBy(T c);

    default Specification<T> and(Specification<T> other) {
        return c -> isSatisfiedBy(c) && other.isSatisfiedBy(c);
    }

    default Specification<T> or(Specification<T> other) {
        return c -> isSatisfiedBy(c) || other.isSatisfiedBy(c);
    }

    default Specification<T> not() {
        return c -> !isSatisfiedBy(c);
    }
}

public record Customer(int age, boolean licensed) {
}

public final class AdultSpecification implements Specification<Customer> {
    private final int minAge;

    public AdultSpecification(int minAge) {
        this.minAge = minAge;
    }

    public boolean isSatisfiedBy(Customer c) {
        return c.age() >= minAge;
    }
}

public final class LicensedSpecification implements Specification<Customer> {
    public boolean isSatisfiedBy(Customer c) {
        return c.licensed();
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Specification<Customer> eligible =
                new AdultSpecification(18).and(new LicensedSpecification());
        System.out.println(eligible.isSatisfiedBy(new Customer(20, true)));
    }
}
```

For database queries, translate only the specifications the query layer understands instead of evaluating every candidate in memory.

## Related Patterns

- **Composite** builds trees of combined specifications.
- **Strategy** swaps one algorithm; Specification composes predicates.
- **Interpreter** evaluates structured rules; Specification evaluates predicates.
- **Repository** can use specifications to build query criteria.
