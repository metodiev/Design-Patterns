# Active Record Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Wrap a row in a database table in an object that embeds both the row data and the database access logic for that row.

## Problem

With a Data Mapper, every domain object needs a separate mapper class. For simple CRUD applications this adds ceremony. Active Record combines the row's data and persistence methods in one class, so calls such as `user.save()` and `User.findById(7)` work directly.

## When to Use

- When the application is predominantly CRUD with little domain logic.
- When a table maps closely to an object.
- When rapid development and simplicity matter more than strict layering.
- When the chosen framework or ORM expects this style.

## When Not to Use

- When the domain model is complex or must be independent of persistence.
- When domain logic must be unit tested without a database.
- When the database schema diverges from the object model.
- When multiple storage targets are required.

## Pros

1. Simple and direct to use.
2. One class per table reduces boilerplate.
3. Fast to build for CRUD applications.
4. Familiar in many frameworks.

## Cons

1. Mixes domain logic with persistence concerns.
2. Hard to test without a database.
3. Couples objects to the database schema.
4. Can grow into a large object as behavior accumulates.

## Structure

```mermaid
classDiagram
    class ActiveRecord {
        #long id
        +findById(long id) Optional
        +save() void
        +delete() void
    }
    class User {
        -String email
        +getEmail() String
        +setEmail(String email) void
        +save() void
    }
    class users {
        <<table>>
        +id BIGINT
        +email VARCHAR
    }
    ActiveRecord <|-- User
    User --> users : maps to one row
```

```mermaid
sequenceDiagram
    participant Client
    participant User as User Active Record
    participant DB as Database
    Client->>User: User.findById(7)
    User->>DB: SELECT id, email FROM users WHERE id = 7
    DB-->>User: row
    User-->>Client: user instance
    Client->>User: setEmail("alice@example.com")
    Client->>User: save()
    User->>DB: UPDATE users SET email = ? WHERE id = 7
    DB-->>User: 1 row updated
    User-->>Client: done
```

## Code Example (Java)

```java
import java.sql.*;
import java.util.Optional;

public class User {
    private final Connection connection;
    private final long id;
    private String email;

    public User(Connection connection, long id, String email) {
        this.connection = connection;
        this.id = id;
        this.email = email;
    }

    public static Optional<User> findById(Connection connection, long id) throws SQLException {
        String sql = "SELECT id, email FROM users WHERE id = ?";
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setLong(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next()
                        ? Optional.of(new User(connection, rs.getLong("id"), rs.getString("email")))
                        : Optional.empty();
            }
        }
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public void save() throws SQLException {
        String sql = "UPDATE users SET email = ? WHERE id = ?";
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, email);
            ps.setLong(2, id);
            ps.executeUpdate();
        }
    }
}
```

### Usage

```java
User user = User.findById(connection, 7).orElseThrow();
user.setEmail("alice@example.com");
user.save();
```

## Related Patterns

- **Data Mapper** separates persistence from the domain object; Active Record embeds it.
- **Repository** is usually built on Data Mapper rather than Active Record.
- **Table Data Gateway** and **Row Data Gateway** isolate SQL in dedicated gateway objects.
- **Transaction Script** often operates directly on Active Record objects.
- **Domain Model** and **Value Object** keep behavior separate from persistence, unlike Active Record.
