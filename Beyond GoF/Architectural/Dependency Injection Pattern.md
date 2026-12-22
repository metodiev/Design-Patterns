# Dependency Injection Pattern

> This pattern is an architectural/creational technique, not one of the original Gang of Four (GoF) 23 patterns. It is a practical way to apply the Dependency Inversion Principle.

## Intent

Provide an object's dependencies from the outside instead of letting the object create them itself.

Dependency Injection (DI) separates **construction** from **usage**: a class declares what it needs, and a composition root (or DI container) supplies the concrete implementations.

## Problem

When a class creates its own dependencies with `new`, it is tightly coupled to concrete implementations. It becomes difficult to:

- Replace implementations for testing.
- Configure different behavior for different environments.
- Follow the Dependency Inversion Principle.
- Reuse the class with a different collaborator.

```java
// Tight coupling: hard to test and impossible to replace.
public class NotificationService {
    private final EmailSender sender = new EmailSender();
}
```

## When to Use

- When classes depend on services, repositories, or external resources.
- When you want to test classes with mock or fake dependencies.
- When implementations should be selected at configuration time.
- When applying the Dependency Inversion Principle.

## When Not to Use

- When a simple value object or standard-library collection does not need injection.
- When the overhead of a DI framework is unnecessary for a small application.
- When injecting everything would make constructors unwieldy; group dependencies into cohesive services first.

## Pros

1. Decouples classes from concrete implementations.
2. Makes unit testing and mocking straightforward.
3. Improves configuration flexibility.
4. Makes dependencies explicit in constructors.
5. Supports the **Dependency Inversion Principle** and **Single Responsibility Principle**.

## Cons

1. Can introduce more interfaces and wiring code.
2. DI frameworks add a learning curve and runtime complexity.
3. Misuse can lead to passing too many dependencies into one class.

## Types of Dependency Injection

1. **Constructor injection** — dependencies are provided through the constructor (preferred).
2. **Setter injection** — dependencies are provided through setter methods.
3. **Method injection** — dependencies are passed into the method that needs them.
4. **Interface injection** — the dependency implements an interface that injects it into the client.

## Structure

```mermaid
classDiagram
    class NotificationService {
        -MessageSender sender
        +NotificationService(MessageSender sender)
        +notifyUser(String message) void
    }
    class MessageSender {
        <<interface>>
        +send(String message) void
    }
    class EmailSender {
        +send(String message) void
    }
    class SmsSender {
        +send(String message) void
    }
    class Main
    NotificationService --> MessageSender : depends on abstraction
    MessageSender <|.. EmailSender
    MessageSender <|.. SmsSender
    Main ..> NotificationService : constructs with dependency
```

```mermaid
sequenceDiagram
    participant Main
    participant Email as EmailSender
    participant Service as NotificationService
    Main->>Email: new EmailSender()
    Main->>Service: new NotificationService(sender)
    Main->>Service: notifyUser("Welcome!")
    Service->>Email: send("Welcome!")
    Email-->>Service: sent
```

## Code Example (Java)

### Abstraction and Implementations

```java
public interface MessageSender {
    void send(String message);
}

public class EmailSender implements MessageSender {
    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}

public class SmsSender implements MessageSender {
    @Override
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}
```

### Client with Constructor Injection

```java
import java.util.Objects;

public class NotificationService {
    private final MessageSender sender;

    public NotificationService(MessageSender sender) {
        this.sender = Objects.requireNonNull(sender, "sender must not be null");
    }

    public void notifyUser(String message) {
        sender.send(message);
    }
}
```

### Composition Root

```java
public class Main {
    public static void main(String[] args) {
        // Select the implementation once, at the composition root.
        MessageSender sender = args.length > 0 && args[0].equals("sms")
                ? new SmsSender()
                : new EmailSender();

        NotificationService service = new NotificationService(sender);
        service.notifyUser("Welcome!");
    }
}
```

## Dependency Injection vs Service Locator

A **Service Locator** lets an object ask a global registry for its dependencies:

```java
// Harder to test: dependencies are hidden inside the class.
MessageSender sender = ServiceLocator.get(MessageSender.class);
```

Dependency Injection makes dependencies explicit in the constructor and is generally preferred for testability and clarity.

## Related Patterns

- **Dependency Inversion Principle** states that high-level modules and low-level modules should both depend on abstractions.
- **Strategy** allows an injected dependency to provide interchangeable algorithms.
- **Factory Method** and **Abstract Factory** can be used by the composition root to create implementations.
- **Service Locator** is an alternative, but generally less preferred, pattern for resolving dependencies.
- **Template Method** often calls abstract methods that can be implemented by injected collaborators.
