# Unit of Work Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Maintain a list of objects affected by a business transaction and coordinate writing out changes and resolving concurrency problems.

A Unit of Work keeps track of new, changed, and removed objects during a business operation. When the operation completes, it writes all changes together — usually in a single database transaction.

## Problem

A business operation often changes several entities or aggregates. If each repository call writes to the database immediately, the operation is not atomic, may perform many small writes, and can leave the system in an inconsistent state if a later step fails.

A Unit of Work collects all changes and commits them as one coordinated unit.

## When to Use

- When a business transaction modifies multiple objects or aggregates.
- When changes must be saved atomically.
- When you want to reduce database round trips.
- When you need to coordinate changes across multiple repositories.

## When Not to Use

- When operations touch a single aggregate and a simple repository `save` is sufficient.
- When using a framework or ORM that already provides a unit-of-work abstraction cleanly.
- When long-lived units of work would hold locks or stale data for too long.

## Pros

1. Coordinates changes across multiple objects atomically.
2. Reduces database round trips by batching writes.
3. Centralizes transaction boundaries.
4. Makes it easier to track changes for auditing or concurrency checks.

## Cons

1. Adds complexity and state tracking.
2. Long-lived units of work can cause locking and stale data issues.
3. Must be carefully integrated with the ORM or data mapper.

## Structure

```mermaid
classDiagram
    class UnitOfWork {
        -Set newObjects
        -Set dirtyObjects
        -Set removedObjects
        +registerNew(Object object) void
        +registerDirty(Object object) void
        +registerRemoved(Object object) void
        +commit() void
        +rollback() void
    }
    class UserMapper {
        +insert(User user) void
        +update(User user) void
        +delete(User user) void
    }
    class User {
        -long id
        -String email
    }
    class UserService
    UnitOfWork --> UserMapper : uses on commit
    UserMapper --> User : maps
    UserService --> UnitOfWork : coordinates changes
```

```mermaid
sequenceDiagram
    participant Service as UserService
    participant UoW as UnitOfWork
    participant Mapper as UserMapper
    participant DB as Database
    Service->>UoW: registerNew(user)
    Service->>UoW: registerDirty(existingUser)
    Service->>UoW: registerRemoved(oldUser)
    Service->>UoW: commit()
    UoW->>DB: BEGIN TRANSACTION
    UoW->>Mapper: insert(user)
    UoW->>Mapper: update(existingUser)
    UoW->>Mapper: delete(oldUser)
    UoW->>DB: COMMIT
    DB-->>UoW: success
    UoW-->>Service: committed
```

## Code Example (Java)

### Domain Object and Mapper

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

public class UserMapper {
    public void insert(User user) {
        System.out.println("INSERT user " + user.getId() + " " + user.getEmail());
    }

    public void update(User user) {
        System.out.println("UPDATE user " + user.getId() + " " + user.getEmail());
    }

    public void delete(User user) {
        System.out.println("DELETE user " + user.getId());
    }
}
```

### Unit of Work

```java
import java.util.LinkedHashSet;
import java.util.Set;

public class UnitOfWork {
    private final UserMapper mapper = new UserMapper();
    private final Set<User> newUsers = new LinkedHashSet<>();
    private final Set<User> dirtyUsers = new LinkedHashSet<>();
    private final Set<User> removedUsers = new LinkedHashSet<>();

    public void registerNew(User user) {
        newUsers.add(user);
    }

    public void registerDirty(User user) {
        dirtyUsers.add(user);
    }

    public void registerRemoved(User user) {
        newUsers.remove(user);
        removedUsers.add(user);
    }

    public void commit() {
        System.out.println("BEGIN TRANSACTION");
        try {
            for (User user : newUsers) {
                mapper.insert(user);
            }
            for (User user : dirtyUsers) {
                mapper.update(user);
            }
            for (User user : removedUsers) {
                mapper.delete(user);
            }
            System.out.println("COMMIT");
            clear();
        } catch (RuntimeException e) {
            rollback();
            throw e;
        }
    }

    public void rollback() {
        System.out.println("ROLLBACK");
        clear();
    }

    private void clear() {
        newUsers.clear();
        dirtyUsers.clear();
        removedUsers.clear();
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        User existing = new User(1, "old@example.com");
        existing.changeEmail("new@example.com");
        User created = new User(2, "alice@example.com");

        UnitOfWork unitOfWork = new UnitOfWork();
        unitOfWork.registerNew(created);
        unitOfWork.registerDirty(existing);
        unitOfWork.commit();
    }
}
```

## Related Patterns

- **Repository** provides collection-like access to domain objects and often participates in a Unit of Work.
- **Data Mapper** performs the actual persistence operations during commit.
- **Service Layer** typically defines the transaction boundary that creates and commits a Unit of Work.
- **Identity Map** ensures each object is loaded only once within a unit of work.
- **Transaction Script** organizes logic per transaction; Unit of Work supports richer domain models.
