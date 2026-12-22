# Row Data Gateway Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Create an object that acts as a gateway to a single row in a database table. Each instance corresponds to one row and holds its data along with update and delete operations.

## Problem

A Table Data Gateway passes raw records or maps, forcing callers to know column names and types. A Row Data Gateway instead provides one typed object per row. It gives callers fields and persistence methods while still containing no domain logic, unlike an Active Record.

## When to Use

- When row-oriented access is sufficient and no rich domain model is needed.
- When callers want typed fields instead of raw maps or result sets.
- When each table row maps cleanly to one object.
- When you want Active Record simplicity without business behavior.

## When Not to Use

- When domain rules and invariants belong on the objects; use a Domain Model.
- When complex object graphs require coordinated mapping.
- When many different queries return the same table data with different shapes.
- When an ORM already supplies identical behavior.

## Pros

1. Provides typed access to row fields.
2. Keeps SQL for a row in one place.
3. Simpler than a full Data Mapper.
4. Works well with Transaction Script and Service Layer.

## Cons

1. Produces anemic objects that only carry data.
2. One object per row can add noise in large batches.
3. Joins and multi-table operations do not fit neatly.
4. Business logic may creep in over time.

## Structure

```mermaid
classDiagram
    class UserRowGateway {
        -long id
        -String email
        +getEmail() String
        +setEmail(String email) void
        +update() void
    }
    class UserFinder {
        +findById(long id) UserRowGateway
    }
    class users {
        <<table>>
        +id BIGINT
        +email VARCHAR
    }
    UserFinder ..> UserRowGateway : creates
    UserRowGateway --> users : maps one row
```

```mermaid
sequenceDiagram
    participant Client
    participant Finder as UserFinder
    participant Row as UserRowGateway
    participant DB as Database
    Client->>Finder: findById(7)
    Finder->>DB: SELECT id, email FROM users WHERE id = 7
    DB-->>Finder: row
    Finder-->>Client: UserRowGateway(7, email)
    Client->>Row: setEmail("b@example.com")
    Client->>Row: update()
    Row->>DB: UPDATE users SET email = ? WHERE id = 7
    DB-->>Row: 1 row updated
    Row-->>Client: done
```

## Code Example (Java)

### Row Gateway

```java
import java.sql.*;

public class UserRowGateway {
    private final Connection connection;
    private final long id;
    private String email;

    public UserRowGateway(Connection connection, long id, String email) {
        this.connection = connection;
        this.id = id;
        this.email = email;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public void update() throws SQLException {
        String sql = "UPDATE users SET email = ? WHERE id = ?";
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, email);
            ps.setLong(2, id);
            ps.executeUpdate();
        }
    }
}
```

### Finder

```java
import java.sql.*;

public class UserFinder {
    private final Connection connection;

    public UserFinder(Connection connection) {
        this.connection = connection;
    }

    public UserRowGateway findById(long id) throws SQLException {
        String sql = "SELECT id, email FROM users WHERE id = ?";
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setLong(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                if (!rs.next()) {
                    return null;
                }
                return new UserRowGateway(
                        connection, rs.getLong("id"), rs.getString("email"));
            }
        }
    }
}
```

## Related Patterns

- **Table Data Gateway** represents a whole table; Row Data Gateway represents one row.
- **Active Record** adds domain behavior to a row object.
- **Data Mapper** separates domain objects from database mapping.
- **Identity Map** can ensure one gateway instance per loaded row.
