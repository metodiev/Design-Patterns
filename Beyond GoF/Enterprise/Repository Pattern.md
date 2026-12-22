# Repository Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Mediate between the domain and data mapping layers using a collection-like interface for accessing domain objects.

A Repository provides an in-memory-like interface for loading and saving domain objects while hiding the details of persistence: SQL, ORM, HTTP APIs, or file storage.

## Problem

Domain code that directly uses SQL, ORM entities, or database-specific APIs becomes coupled to the persistence technology. Business logic tests require a database, and changing the storage mechanism requires changing domain code.

The Repository pattern introduces an abstraction that looks like a collection of domain objects. Domain and application code depend on the repository interface; infrastructure code provides the implementation.

## When to Use

- When you want to decouple domain logic from persistence details.
- When you need to test business logic without a real database.
- When you want a collection-like API for domain aggregates.
- When persistence logic is complex enough to deserve its own abstraction.

## When Not to Use

- When the application is a simple CRUD screen over a single table; a DAO or direct query may be enough.
- When the repository would only wrap an ORM with no added abstraction value.
- When the team would turn the repository into a leaky abstraction full of query-specific methods.

## Pros

1. Separates domain logic from persistence details.
2. Makes domain logic easier to unit test with in-memory fake repositories.
3. Provides a clear collection-like API for aggregate access.
4. Centralizes query and mapping logic.

## Cons

1. Adds an abstraction layer and more interfaces/classes.
2. Can leak persistence concerns if query methods are added carelessly.
3. Complex queries may not fit a generic collection-like interface.
4. Repositories should usually work with aggregates, not every individual entity.

## Structure

```mermaid
classDiagram
    class User {
        -long id
        -String email
        +getId() long
        +getEmail() String
    }
    class UserRepository {
        <<interface>>
        +findById(long id) Optional
        +findAll() List
        +save(User user) void
        +delete(long id) void
    }
    class InMemoryUserRepository {
        -Map users
        +findById(long id) Optional
        +findAll() List
        +save(User user) void
        +delete(long id) void
    }
    class UserService {
        -UserRepository repository
        +findUser(long id) Optional
    }
    UserRepository <|.. InMemoryUserRepository
    UserRepository --> User : manages
    UserService --> UserRepository : depends on abstraction
```

```mermaid
sequenceDiagram
    participant Client
    participant Service as UserService
    participant Repo as UserRepository
    participant Store as Database
    Client->>Service: findUser(42)
    Service->>Repo: findById(42)
    Repo->>Store: SELECT * FROM users WHERE id = 42
    Store-->>Repo: row
    Repo-->>Service: Optional<User>
    Service-->>Client: User or empty
```

## Code Example (Java)

### Domain Entity

```java
public class User {
    private final long id;
    private String email;

    public User(long id, String email) {
        this.id = id;
        this.email = email;
    }

    public long getId() {
        return id;
    }

    public String getEmail() {
        return email;
    }

    public void changeEmail(String email) {
        this.email = email;
    }
}
```

### Repository Interface

```java
import java.util.List;
import java.util.Optional;

public interface UserRepository {
    Optional<User> findById(long id);
    List<User> findAll();
    void save(User user);
    void delete(long id);
}
```

### In-Memory Implementation

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;

public class InMemoryUserRepository implements UserRepository {
    private final Map<Long, User> users = new HashMap<>();

    @Override
    public Optional<User> findById(long id) {
        return Optional.ofNullable(users.get(id));
    }

    @Override
    public List<User> findAll() {
        return new ArrayList<>(users.values());
    }

    @Override
    public void save(User user) {
        users.put(user.getId(), user);
    }

    @Override
    public void delete(long id) {
        users.remove(id);
    }
}
```

### Service Using the Repository

```java
import java.util.Optional;

public class UserService {
    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }

    public Optional<User> findUser(long id) {
        return repository.findById(id);
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        UserRepository repository = new InMemoryUserRepository();
        repository.save(new User(1, "alice@example.com"));

        UserService service = new UserService(repository);
        service.findUser(1).ifPresent(user ->
                System.out.println("Found: " + user.getEmail()));
    }
}
```

## Related Patterns

- **Unit of Work** coordinates changes to multiple repositories in a single transaction.
- **Service Layer** defines the application boundary and uses repositories.
- **Data Mapper** moves data between domain objects and the database.
- **Data Transfer Object** carries repository data across layer boundaries.
- **Façade** can simplify access to multiple repositories.
- **Specification** can encapsulate query criteria when repositories need richer querying.
