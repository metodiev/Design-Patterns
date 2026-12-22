# Data Mapper Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Transfer data between domain objects and a database while keeping the objects, the database schema, and the mapping code independent of each other.

## Problem

When domain objects know how to persist themselves, business logic becomes coupled to SQL and schema details. Schema changes force domain changes, and testing requires a database. A Data Mapper isolates persistence logic in dedicated mapper classes.

## When to Use

- When the domain model must remain independent of persistence technology.
- When the object model and relational schema differ significantly.
- When you need a rich domain model with behavior.

## When Not to Use

- When the application is simple CRUD; Active Record is usually simpler.
- When an ORM already provides a mature mapper and hides this concern.
- When one mapper per field would add ceremony without value.

## Pros

1. Keeps domain objects free of persistence code.
2. Supports rich domain models and clean layering.
3. Isolates schema changes inside mapper classes.

## Cons

1. Requires extra mapper classes and mapping code.
2. Can duplicate identity and loading concerns handled by an ORM.
3. Naive relation loading can produce N+1 queries.

## Structure

```mermaid
classDiagram
    class User {
        -long id
        -String email
        +getId() long
        +getEmail() String
        +changeEmail(String email) void
    }
    class UserMapper {
        -Connection connection
        +findById(long id) Optional
        +save(User user) void
    }
    class UserService {
        -UserMapper mapper
        +renameUser(long id, String email) void
    }
    class users {
        <<table>>
        +id BIGINT
        +email VARCHAR
    }
    UserService --> UserMapper : uses
    UserMapper ..> User : creates
    UserMapper --> users : maps to
```

```mermaid
sequenceDiagram
    participant Client
    participant Service as UserService
    participant Mapper as UserMapper
    participant DB as Database
    Client->>Service: renameUser(7, "a@example.com")
    Service->>Mapper: findById(7)
    Mapper->>DB: SELECT id, email FROM users WHERE id = 7
    DB-->>Mapper: row
    Mapper-->>Service: Optional of User
    Service->>Mapper: save(user)
    Mapper->>DB: UPDATE users SET email = ? WHERE id = 7
    Service-->>Client: done
```

## Code Example (Java)

### Domain Object

```java
public class User {
    private final long id;
    private String email;

    public User(long id, String email) {
        this.id = id;
        this.email = email;
    }

    public long getId() { return id; }
    public String getEmail() { return email; }
    public void changeEmail(String email) { this.email = email; }
}
```

### Mapper

```java
import java.sql.*;
import java.util.Optional;

public class UserMapper {
    private final Connection connection;

    public UserMapper(Connection connection) {
        this.connection = connection;
    }

    public Optional<User> findById(long id) throws SQLException {
        String sql = "SELECT id, email FROM users WHERE id = ?";
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setLong(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next()
                        ? Optional.of(new User(rs.getLong("id"), rs.getString("email")))
                        : Optional.empty();
            }
        }
    }

    public void save(User user) throws SQLException {
        String sql = "UPDATE users SET email = ? WHERE id = ?";
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, user.getEmail());
            ps.setLong(2, user.getId());
            ps.executeUpdate();
        }
    }
}
```

### Usage

```java
User user = mapper.findById(7).orElseThrow();
user.changeEmail("alice@example.com");
mapper.save(user);
```

## Related Patterns

- **Repository** builds on Data Mapper to expose a collection-like interface for aggregates.
- **Identity Map** ensures each database row maps to a single object instance.
- **Unit of Work** tracks changes and coordinates writes through mappers.
