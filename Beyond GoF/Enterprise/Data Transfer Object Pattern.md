# Data Transfer Object (DTO) Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Create a simple object that carries data between layers or processes, reducing the number of calls and decoupling the internal domain model from external representations.

A DTO typically contains only fields, getters, and sometimes constructors or builders. It should not contain business logic.

## Problem

Passing domain entities across boundaries can leak internal details, expose sensitive fields, and create tight coupling between layers or services. Calling remote or service methods field-by-field can also cause many round trips.

A DTO bundles the data needed by the caller into one serializable object.

## When to Use

- At boundaries between layers, processes, or services.
- When a remote call should return or accept several related values in one request.
- When the external API shape differs from the domain model.
- When you want to avoid exposing internal entity fields such as passwords or audit data.

## When Not to Use

- When passing data within the same layer where the domain object is appropriate.
- When the DTO would be an exact mirror of an entity with no boundary or decoupling benefit.
- When DTOs with behavior start replacing a proper domain model.

## Pros

1. Decouples the domain model from API or UI representations.
2. Reduces remote calls by bundling data.
3. Prevents sensitive domain fields from leaking.
4. Makes serialization and versioning explicit.

## Cons

1. Adds mapping code and extra classes.
2. Can lead to an anemic, procedural design if overused.
3. DTOs and entities must be kept in sync during changes.

## DTO vs Domain Entity vs Value Object

| Concept | Purpose | Behavior |
| --- | --- | --- |
| **Domain Entity** | Represents a domain concept with identity and behavior. | Contains business logic. |
| **DTO** | Carries data across a boundary. | No business logic. |
| **Value Object** | Describes an immutable value such as money or email. | Contains validation/equality logic, no identity. |

## Structure

```mermaid
classDiagram
    class User {
        -long id
        -String email
        -String passwordHash
        +getId() long
        +getEmail() String
    }
    class UserDto {
        <<record>>
        +long id
        +String email
    }
    class UserMapper {
        +toDto(User user) UserDto
    }
    class UserRepository {
        <<interface>>
        +findAll() List
    }
    class UserService {
        -UserRepository repository
        -UserMapper mapper
        +listUsers() List
    }
    class Client
    UserService --> UserRepository : uses
    UserService --> UserMapper : uses
    UserMapper ..> User : reads
    UserMapper ..> UserDto : creates
    UserService ..> UserDto : returns
    Client --> UserService : calls
```

```mermaid
sequenceDiagram
    participant Client
    participant Service as UserService
    participant Repo as UserRepository
    participant Mapper as UserMapper
    participant DTO as UserDto
    Client->>Service: listUsers()
    Service->>Repo: findAll()
    Repo-->>Service: List<User>
    loop each user
        Service->>Mapper: toDto(user)
        Mapper->>DTO: new UserDto(id, email)
        Mapper-->>Service: UserDto
    end
    Service-->>Client: List<UserDto>
```

## Code Example (Java)

### Domain Entity

```java
public class User {
    private final long id;
    private final String email;
    private final String passwordHash;

    public User(long id, String email, String passwordHash) {
        this.id = id;
        this.email = email;
        this.passwordHash = passwordHash;
    }

    public long getId() {
        return id;
    }

    public String getEmail() {
        return email;
    }

    public String getPasswordHash() {
        return passwordHash;
    }
}
```

### DTO and Mapper

```java
public record UserDto(long id, String email) {
}
```

```java
public class UserMapper {
    public UserDto toDto(User user) {
        return new UserDto(user.getId(), user.getEmail());
    }
}
```

### Service and Repository

```java
import java.util.List;

public interface UserRepository {
    List<User> findAll();
}

public class UserService {
    private final UserRepository repository;
    private final UserMapper mapper;

    public UserService(UserRepository repository, UserMapper mapper) {
        this.repository = repository;
        this.mapper = mapper;
    }

    public List<UserDto> listUsers() {
        return repository.findAll().stream()
                .map(mapper::toDto)
                .toList();
    }
}
```

### Usage

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        UserRepository repository = () -> List.of(
                new User(1, "alice@example.com", "secret-hash")
        );

        UserService service = new UserService(repository, new UserMapper());
        for (UserDto dto : service.listUsers()) {
            System.out.println(dto.id() + " " + dto.email());
        }
    }
}
```

The DTO intentionally omits `passwordHash`, protecting sensitive data at the boundary.

## Related Patterns

- **Service Layer** often returns and accepts DTOs.
- **Repository** provides domain objects that are mapped to DTOs.
- **Data Mapper** maps between domain objects and persistence structures; a DTO mapper maps between domain objects and boundary representations.
- **Façade** can return DTOs to simplify subsystem access.
- **Builder** is useful when a DTO has many optional fields.
- **Value Object** is a different concept: it represents a domain value rather than a transport structure.
