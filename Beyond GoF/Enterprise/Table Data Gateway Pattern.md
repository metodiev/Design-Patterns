# Table Data Gateway Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Define an object that acts as a gateway to a single database table, containing all the SQL needed to read and write rows in that table.

## Problem

When SQL for a table is scattered across services and mappers, the same statements are duplicated and schema changes require edits in many places. A Table Data Gateway centralizes all access to one table behind a small, consistent API. Callers work with rows rather than with SQL details.

## When to Use

- When application code is table-oriented and uses simple CRUD operations.
- When the same SQL statements are needed in several places.
- When you want to isolate schema details from services.
- When a rich domain model or Data Mapper is not required.

## When Not to Use

- When the object model differs significantly from the table structure.
- When you need domain behavior, not just data access; consider a Domain Model.
- When complex joins and graph loading dominate the persistence needs.
- When an ORM already provides equivalent table-level access.

## Pros

1. Centralizes all SQL for a table in one class.
2. Keeps schema details out of application services.
3. Simple, predictable API for CRUD operations.
4. Easy to replace with a mock for service tests.

## Cons

1. Returns raw rows or maps, so callers depend on column names.
2. One class per table can multiply into many similar classes.
3. Business logic tends to leak into gateways as requirements grow.
4. Cross-table queries and joins become awkward to place.

## Structure

```mermaid
classDiagram
    class UserTableGateway {
        -Connection connection
        +findById(long id) Optional
        +update(long id, String email) void
    }
    class UserService {
        -UserTableGateway gateway
        +renameUser(long id, String email) void
    }
    class users {
        <<table>>
        +id BIGINT
        +email VARCHAR
    }
    UserService --> UserTableGateway : uses
    UserTableGateway --> users : all SQL for table
```

```mermaid
sequenceDiagram
    participant Service as UserService
    participant GW as UserTableGateway
    participant DB as Database
    Service->>GW: findById(7)
    GW->>DB: SELECT id, email FROM users WHERE id = ?
    DB-->>GW: row
    GW-->>Service: row map
    Service->>GW: update(7, "a@example.com")
    GW->>DB: UPDATE users SET email = ? WHERE id = ?
    DB-->>GW: rows affected
    GW-->>Service: done
```

## Code Example (Java)

```java
import java.sql.*;
import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

public class UserTableGateway {
    private final Connection connection;

    public UserTableGateway(Connection connection) {
        this.connection = connection;
    }

    public Optional<Map<String, Object>> findById(long id) throws SQLException {
        String sql = "SELECT id, email FROM users WHERE id = ?";
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setLong(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                if (!rs.next()) {
                    return Optional.empty();
                }
                Map<String, Object> row = new HashMap<>();
                row.put("id", rs.getLong("id"));
                row.put("email", rs.getString("email"));
                return Optional.of(row);
            }
        }
    }

    public void update(long id, String email) throws SQLException {
        String sql = "UPDATE users SET email = ? WHERE id = ?";
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, email);
            ps.setLong(2, id);
            ps.executeUpdate();
        }
    }
}
```

## Related Patterns

- **Row Data Gateway** gives each row its own object; Table Data Gateway represents the whole table.
- **Active Record** adds domain behavior and persistence to a row object.
- **Data Mapper** maps rows into domain objects that are independent of the schema.
- **Repository** builds a domain-oriented abstraction over gateways or mappers.
- **Transaction Script** often uses table gateways to persist its changes.
- **Table Module** combines table gateway access with table-level domain logic.
