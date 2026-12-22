# Service Locator Pattern

> This pattern is not one of the original Gang of Four (GoF) 23 patterns. It is an architectural lookup pattern, often considered an anti-pattern.

## Intent

Provide a central registry that resolves dependencies by a key or type, so clients do not need to construct or locate implementations themselves.

## Problem

A codebase may need to locate services in many places, especially in plugins or legacy frameworks. Explicit dependencies can create large constructors, while a Service Locator centralizes lookup at the cost of hiding dependencies and deferring errors to runtime.

## When to Use

- When a framework or legacy platform requires runtime service lookup.
- When plugins register implementations dynamically.
- When a container must expose services to code it did not create.

## When Not to Use

- When constructor or method injection is available; prefer explicit dependencies.
- When compile-time safety and clear dependency graphs matter.
- When hidden runtime failures would be costly in production.

## Pros

1. Centralizes service registration and lookup.
2. Allows implementations to be replaced without changing clients.
3. Supports plugin and modular architectures.

## Cons

1. Hides dependencies, making APIs less honest.
2. Errors appear at runtime when a service is missing.
3. Tests need a configured locator or global reset.
4. Conflicts with Dependency Inversion and complicates refactoring.

## Structure

```mermaid
classDiagram
    class ServiceLocator {
        -Map services
        -ServiceLocator()
        +getInstance() ServiceLocator
        +register(Class type, Object service) void
        +resolve(Class type) Object
    }
    class NotificationService {
        <<interface>>
        +send(String message) void
    }
    class EmailService {
        +send(String message) void
    }
    class Client {
        +notifyUser(String message) void
    }
    ServiceLocator o-- NotificationService : stores
    NotificationService <|.. EmailService
    Client --> ServiceLocator : resolves
```

```mermaid
sequenceDiagram
    participant Client
    participant Locator as ServiceLocator
    participant Service as NotificationService
    Client->>Locator: resolve(NotificationService.class)
    alt service registered
        Locator-->>Client: EmailService
    else service missing
        Locator-->>Client: throw IllegalStateException
    end
    Client->>Service: send(message)
```

## Code Example (Java)

### Locator

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public final class ServiceLocator {
    private static final ServiceLocator INSTANCE = new ServiceLocator();
    private final Map<Class<?>, Object> services = new ConcurrentHashMap<>();

    private ServiceLocator() {
    }

    public static ServiceLocator getInstance() {
        return INSTANCE;
    }

    public <T> void register(Class<T> type, T service) {
        services.put(type, service);
    }

    @SuppressWarnings("unchecked")
    public <T> T resolve(Class<T> type) {
        Object service = services.get(type);
        if (service == null) {
            throw new IllegalStateException("No service registered for " + type.getName());
        }
        return (T) service;
    }
}
```

### Service and Usage

```java
public interface NotificationService {
    void send(String message);
}

public final class EmailService implements NotificationService {
    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}

public class Main {
    public static void main(String[] args) {
        ServiceLocator locator = ServiceLocator.getInstance();
        locator.register(NotificationService.class, new EmailService());
        locator.resolve(NotificationService.class).send("Order shipped");
    }
}
```

Prefer passing `NotificationService` into constructors. If lookup is unavoidable, isolate it at application boundaries.

## Related Patterns

- **Dependency Injection** is the preferred alternative for supplying dependencies.
- **Singleton** models a single global locator.
- **Factory Method** and **Abstract Factory** create objects without a lookup registry.
- **Registry** maps names to objects; Service Locator resolves dependencies by type or key.
