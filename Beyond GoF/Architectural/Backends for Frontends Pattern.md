# Backends for Frontends Pattern

> This pattern is an architectural pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Create a dedicated backend service for each distinct frontend or user experience. Each **Backend for Frontend (BFF)** exposes the API that its client needs, aggregates calls to downstream services, and transforms data into the client's preferred shape.

## Problem

A single general-purpose API shared by web, mobile, and other clients forces every client to deal with fields and calls it does not need. Mobile clients suffer from chatty calls and oversized payloads, multiple round trips increase latency, and the shared API becomes a compromise that satisfies no client well.

BFFs tailor the API surface per client while keeping downstream services focused on domain logic.

## When to Use

- When the same system serves multiple client types with different needs.
- When clients need aggregation across many downstream services.
- When optimizing payloads and round trips for constrained devices.
- When different teams own different frontends and their APIs.

## When Not to Use

- When there is only a single client and a simple API.
- When creating a BFF per client would duplicate logic excessively.
- When the organization cannot own and operate additional services.
- When downstream services can directly serve client needs cleanly.

## Pros

1. APIs are tailored to each client experience.
2. Reduces chatty calls and payload size for constrained clients.
3. Decouples frontend evolution from backend service contracts.
4. Provides a natural place for client-specific aggregation and caching.
5. Frontend teams can move autonomously.

## Cons

1. More services to build, deploy, and monitor.
2. Logic risks being duplicated across BFFs.
3. May introduce an extra network hop.
4. Can drift into a shared "smart" layer that recreates the monolith.

## Structure

```mermaid
flowchart LR
    Web["Web App"] --> WB["Web BFF"]
    Mobile["Mobile App"] --> MB["Mobile BFF"]
    WB --> U["User Service"]
    WB --> O["Order Service"]
    MB --> U
    MB --> O
    MB --> P["Product Service"]
```

```mermaid
sequenceDiagram
    participant Mobile as Mobile App
    participant BFF as Mobile BFF
    participant User as User Service
    participant Order as Order Service
    Mobile->>BFF: GET /mobile/home-screen
    BFF->>User: getUserSummary(userId)
    BFF->>Order: getRecentOrders(userId)
    User-->>BFF: user summary
    Order-->>BFF: recent orders
    BFF-->>Mobile: combined mobile view model
```

## Example (Java)

```java
public interface UserClient {
    UserSummary getUserSummary(String userId);
}

public interface OrderClient {
    List<OrderSummary> getRecentOrders(String userId);
}
```

```java
public record HomeScreen(String userName, int orderCount, String lastOrderId) {}
```

```java
public class MobileBffController {
    private final UserClient users;
    private final OrderClient orders;

    public MobileBffController(UserClient users, OrderClient orders) {
        this.users = users;
        this.orders = orders;
    }

    public HomeScreen getHomeScreen(String userId) {
        UserSummary user = users.getUserSummary(userId);
        List<OrderSummary> recent = orders.getRecentOrders(userId);
        String lastOrderId = recent.isEmpty() ? null : recent.get(0).id();
        return new HomeScreen(user.name(), recent.size(), lastOrderId);
    }
}
```

## Related Patterns

- **API Gateway** routes external traffic; a BFF often sits behind or alongside it as a client-specific gateway.
- **Microservices** are the downstream services that BFFs aggregate.
- **Client-Server** is the underlying interaction model.
- **Facade** simplifies access to a subsystem; a BFF is a client-specific facade.
- **Adapter** translates between client expectations and downstream contracts.
- **Aggregator** composes results from multiple services, which is a core BFF responsibility.
