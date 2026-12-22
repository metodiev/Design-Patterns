# Null Object Pattern

> This pattern is not one of the original Gang of Four (GoF) 23 patterns. It is closely related to the Special Case and Null Object idioms.

## Intent

Provide an object with neutral behavior as a substitute for `null`, so that client code can work without null checks.

## Problem

Client code frequently checks for `null` before using a collaborator:

```java
if (logger != null) {
    logger.log("User created");
}
```

These checks are repeated everywhere, are easy to forget, and can cause `NullPointerException` when a null value slips through. Optional collaborators are especially prone to this problem.

The Null Object pattern replaces `null` with a real object that implements the same interface but does nothing (or provides a sensible default).

## When to Use

- When a collaborator is optional and a neutral default behavior is appropriate.
- When you want to eliminate repeated null checks.
- When a missing object should behave like a no-op rather than cause an error.
- When you are working with a design that uses polymorphism instead of conditionals.

## When Not to Use

- When a missing value is an error that should fail fast and be reported.
- When the null object would silently hide bugs.
- When the interface has many methods and implementing a no-op for all of them is impractical.

## Pros

1. Removes repetitive null checks and reduces the chance of `NullPointerException`.
2. Simplifies client code and makes behavior more predictable.
3. Follows the **Liskov Substitution Principle**: the Null Object is a valid substitute for the real object.
4. Works naturally with polymorphism and dependency injection.

## Cons

1. Can hide configuration errors if a no-op object is used unintentionally.
2. Every interface may need an additional Null Object class.
3. If the interface becomes large, maintaining all no-op methods becomes tedious.

## Structure

```mermaid
classDiagram
    class Logger {
        <<interface>>
        +log(String message) void
    }
    class ConsoleLogger {
        +log(String message) void
    }
    class NullLogger {
        -NullLogger()
        +log(String message) void
    }
    class UserService {
        -Logger logger
        +createUser(String name) void
    }
    class Client
    Logger <|.. ConsoleLogger
    Logger <|.. NullLogger
    UserService --> Logger : uses
    Client --> UserService : uses
```

```mermaid
sequenceDiagram
    participant Client
    participant Service as UserService
    participant Logger as NullLogger
    Client->>Service: new UserService(nullLogger)
    Client->>Service: createUser("Alice")
    Service->>Logger: log("Creating user Alice")
    Logger-->>Service: no-op
    Service-->>Client: user created
```

## Code Example (Java)

### Interface and Implementations

```java
public interface Logger {
    void log(String message);
}

public class ConsoleLogger implements Logger {
    @Override
    public void log(String message) {
        System.out.println(message);
    }
}

public final class NullLogger implements Logger {
    public static final NullLogger INSTANCE = new NullLogger();

    private NullLogger() {
    }

    @Override
    public void log(String message) {
        // Intentionally do nothing.
    }
}
```

### Client Class

```java
import java.util.Objects;

public class UserService {
    private final Logger logger;

    public UserService(Logger logger) {
        this.logger = Objects.requireNonNull(logger, "logger must not be null");
    }

    public void createUser(String name) {
        logger.log("Creating user " + name);
        System.out.println("User created: " + name);
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        UserService withLogging = new UserService(new ConsoleLogger());
        withLogging.createUser("Alice");

        UserService withoutLogging = new UserService(NullLogger.INSTANCE);
        withoutLogging.createUser("Bob");
    }
}
```

## Related Patterns

- **Strategy** allows swapping the behavior of an optional collaborator.
- **Proxy** can also provide a surrogate for a real object, but its purpose is to control access rather than represent absence.
- **Special Case** is the broader pattern of representing exceptional situations with dedicated objects.
- **Singleton** is often used to implement a stateless Null Object.
