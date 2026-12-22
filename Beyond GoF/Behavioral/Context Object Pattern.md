# Context Object Pattern

> This pattern is not one of the original Gang of Four (GoF) 23 patterns. It is an architectural pattern for propagating request-scoped information.

## Intent

Encapsulate request-scoped data and related services in a single object that is passed explicitly through the layers that need it.

## Problem

A request often needs shared values in many layers: user identity, tenant, locale, trace ID, or authentication state. Passing each value separately creates long signatures, while global or thread-local storage hides dependencies and complicates concurrency.

A Context Object groups the data and travels with the request, so methods accept one consistent parameter.

## When to Use

- When request-scoped values travel through multiple layers.
- When adding a shared field should not change every signature.
- When transport details must be decoupled from domain services.
- When the context has a clear owner and bounded lifetime.

## When Not to Use

- When only one or two parameters are needed.
- When each method needs a different subset of unrelated values.
- When a long-lived context would retain request data and leak it.
- When a global context would hide dependencies better injected explicitly.

## Pros

1. Reduces parameter lists and signature churn.
2. Propagates request metadata consistently.
3. Decouples domain code from transport details.
4. Provides one place for request-scoped fields.

## Cons

1. Mutable shared context can cause concurrency bugs.
2. Passing a context may hide real dependencies.
3. Context can become a dumping ground for unrelated data.
4. Incorrect lifetime management can leak memory.

## Structure

```mermaid
classDiagram
    class RequestContext {
        -String userId
        -String tenantId
        -String traceId
        +userId() String
        +tenantId() String
        +traceId() String
    }
    class OrderService {
        +placeOrder(String cartId, RequestContext context) String
    }
    class OrderRepository {
        +save(String orderId, RequestContext context) void
    }
    class Client
    Client --> OrderService : creates context
    OrderService --> RequestContext : reads
    OrderService --> OrderRepository : delegates
    OrderRepository --> RequestContext : reads
```

```mermaid
sequenceDiagram
    participant Client
    participant Service as OrderService
    participant Context as RequestContext
    participant Repo as OrderRepository
    Client->>Service: placeOrder("cart-42", context)
    Service->>Context: userId()
    Context-->>Service: "user-7"
    Service->>Repo: save("order-99", context)
    Repo->>Context: tenantId()
    Context-->>Repo: "acme"
    Repo-->>Service: saved
    Service-->>Client: "order-99"
```

## Code Example (Java)

### Context and Collaborators

```java
public record RequestContext(String userId, String tenantId, String traceId) {
}

public final class OrderService {
    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    public String placeOrder(String cartId, RequestContext context) {
        String orderId = "order-" + cartId;
        System.out.println("Placing " + orderId + " for " + context.userId());
        repository.save(orderId, context);
        return orderId;
    }
}

public final class OrderRepository {
    public void save(String orderId, RequestContext context) {
        System.out.println("Saving " + orderId + " for tenant " + context.tenantId());
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        RequestContext context = new RequestContext("user-7", "acme", "trace-123");
        OrderService service = new OrderService(new OrderRepository());
        System.out.println(service.placeOrder("cart-42", context));
    }
}
```

Keep the context immutable where possible, and let a framework or request boundary create and discard it.

## Related Patterns

- **Parameter Object** groups parameters for one call; Context Object carries request-wide state.
- **Chain of Responsibility** handlers can pass a shared context along the chain.
- **Dependency Injection** supplies collaborators; avoid hiding them in the context.
- **Data Transfer Object** moves data between boundaries; Context Object carries execution context.
