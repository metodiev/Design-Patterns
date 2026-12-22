# Multiton Pattern

> This pattern is not one of the original Gang of Four (GoF) 23 patterns. It is a creational idiom that generalizes Singleton to a set of named instances.

## Intent

Ensure that exactly one instance exists for each distinct key and provide controlled access to those instances.

## Problem

A system may need one shared instance per category, such as a tenant, region, or configuration profile. A single Singleton cannot represent multiple categories, while unrestricted creation loses shared state and wastes resources.

The Multiton pattern stores instances in a keyed registry. Clients request an instance by key, and the registry creates it at most once.

## When to Use

- When a fixed or bounded set of keys requires one shared instance per key.
- When instances for different keys must remain isolated from one another.
- When creating an instance is expensive and can be reused across callers.
- When a central access point for those instances is acceptable.

## When Not to Use

- When keys are unbounded; the registry can grow without limit and leak memory.
- When instances have independent lifecycles that a key-based cache cannot manage.
- When a simple map created by a factory or dependency injection container is clearer.
- When global mutable state would make testing or concurrency difficult.

## Pros

1. Guarantees one instance per key and preserves shared state.
2. Reuses expensive objects across requests.
3. Provides a single, consistent lookup point.
4. Separates key-specific creation from client code.

## Cons

1. Introduces global state and hidden dependencies.
2. Requires thread-safe registry access under concurrency.
3. Needs an eviction strategy for unbounded keys.
4. Can make tests leak state between cases.

## Structure

```mermaid
classDiagram
    class TenantContext {
        -Map instances
        -String tenantId
        -TenantContext(String tenantId)
        +getInstance(String tenantId) TenantContext
        +tenantId() String
    }
    class Client
    Client --> TenantContext : requests by key
```

```mermaid
sequenceDiagram
    participant Client
    participant Multiton as TenantContext
    Client->>Multiton: getInstance("acme")
    alt Instance exists
        Multiton-->>Client: existing instance
    else Instance missing
        Multiton->>Multiton: new TenantContext("acme")
        Multiton->>Multiton: store in instances
        Multiton-->>Client: new instance
    end
```

## Code Example (Java)

### Multiton Class

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public final class TenantContext {
    private static final Map<String, TenantContext> INSTANCES = new ConcurrentHashMap<>();
    private final String tenantId;

    private TenantContext(String tenantId) {
        this.tenantId = tenantId;
    }

    public static TenantContext getInstance(String tenantId) {
        return INSTANCES.computeIfAbsent(tenantId, TenantContext::new);
    }

    public String tenantId() {
        return tenantId;
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        TenantContext first = TenantContext.getInstance("acme");
        TenantContext second = TenantContext.getInstance("acme");
        System.out.println(first == second); // true
    }
}
```

Keep the key space bounded or evict idle entries when keys are discovered dynamically.

## Related Patterns

- **Singleton** is a Multiton specialized to a single key.
- **Factory Method** can be used to create instances on a registry miss.
- **Flyweight** shares intrinsic state across many objects; Multiton keeps one instance per key.
- **Service Locator** also maps keys to objects, but does not guarantee unique instances per key.
