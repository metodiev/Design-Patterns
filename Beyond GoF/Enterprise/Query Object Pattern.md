# Query Object Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Represent a database query as an object rather than a raw string, so that queries can be composed, reused, inspected, and tested safely.

## Problem

SQL strings scattered across application code are hard to build dynamically, difficult to test, and risky to concatenate. A Query Object models criteria as objects that produce parameterized SQL fragments and parameters together.

## When to Use

- When queries are built dynamically from optional filters.
- When the same query fragments are reused in several places.
- When you want to compose query conditions in a type-safe manner.
- When query logic should be unit tested without a database.

## When Not to Use

- When a query is a fixed, simple lookup used in one place.
- When an existing persistence framework already provides a query builder.
- When the abstraction would become a thin wrapper around SQL strings.
- When reporting queries are complex and better kept in dedicated SQL or views.

## Pros

1. Encapsulates query criteria and SQL generation in one place.
2. Makes dynamic filters composable through object combinations.
3. Supports parameter binding, reducing SQL injection risk.
4. Allows criteria logic to be tested without a database.

## Cons

1. Adds a parallel object model for queries.
2. Complex SQL features may be awkward to express.
3. Can leak too much SQL detail into query object APIs.

## Structure

```mermaid
classDiagram
    class Criteria {
        <<interface>>
        +sql() String
        +params() List
    }
    class EqualsCriteria {
        -String column
        -Object value
        +sql() String
        +params() List
    }
    class AndCriteria {
        -List parts
        +sql() String
        +params() List
    }
    class UserQuery {
        -Criteria criteria
        +where(Criteria criteria) UserQuery
        +sql() String
        +params() List
    }
    Criteria <|.. EqualsCriteria
    Criteria <|.. AndCriteria
    AndCriteria --> Criteria : children
    UserQuery --> Criteria : composes
```

```mermaid
sequenceDiagram
    participant Client
    participant Query as UserQuery
    participant AndCrit as AndCriteria
    participant Mapper as UserMapper
    participant DB as Database
    Client->>Query: where(new EqualsCriteria("email", value))
    Query->>AndCrit: combine criteria
    AndCrit-->>Query: AndCriteria
    Client->>Query: sql() and params()
    Query->>AndCrit: sql()
    AndCrit-->>Query: "(... ) AND (email = ?)"
    Query-->>Client: SQL and parameters
    Client->>Mapper: findBy(sql, params)
    Mapper->>DB: execute parameterized query
    DB-->>Mapper: rows
```

## Code Example (Java)

```java
import java.util.List;

public interface Criteria {
    String sql();
    List<Object> params();
}

public record EqualsCriteria(String column, Object value) implements Criteria {
    @Override
    public String sql() {
        return column + " = ?";
    }

    @Override
    public List<Object> params() {
        return List.of(value);
    }
}

public class AndCriteria implements Criteria {
    private final List<Criteria> parts;

    public AndCriteria(Criteria... parts) {
        this.parts = List.of(parts);
    }

    @Override
    public String sql() {
        return parts.stream()
                .map(Criteria::sql)
                .reduce((a, b) -> "(" + a + ") AND (" + b + ")")
                .orElse("1 = 1");
    }

    @Override
    public List<Object> params() {
        return parts.stream()
                .flatMap(c -> c.params().stream())
                .toList();
    }
}

public class UserQuery {
    private Criteria criteria = new AndCriteria();

    public UserQuery where(Criteria criteria) {
        this.criteria = new AndCriteria(this.criteria, criteria);
        return this;
    }

    public String sql() {
        return "SELECT id, email FROM users WHERE " + criteria.sql();
    }

    public List<Object> params() {
        return criteria.params();
    }
}
```

## Related Patterns

- **Repository** can accept Query Objects to express dynamic criteria.
- **Specification** also encapsulates criteria, but focuses on domain rules rather than SQL.
- **Data Mapper** can execute a Query Object and map rows to objects.
