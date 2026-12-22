# API Gateway Pattern

> This pattern is a distributed/microservices pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Provide a single entry point for clients to access multiple backend services. The gateway handles cross-cutting concerns such as routing, authentication, authorization, rate limiting, logging, protocol translation, and response aggregation.

## Problem

In a microservices architecture, clients would otherwise need to know the network locations of many services and implement cross-cutting concerns repeatedly. Exposing internal services directly also makes security, rate limiting, and API versioning harder to manage.

An API Gateway sits between clients and backend services, routing requests and applying policies in one place.

```mermaid
flowchart LR
    C["Clients: web, mobile, partners"] --> G["API Gateway"]
    G --> A["Authentication / Authorization"]
    G --> R["Rate Limiting"]
    G --> L["Logging / Tracing"]
    G --> O["Order Service"]
    G --> U["User Service"]
    G --> P["Product Service"]
```

## When to Use

- When multiple clients need access to multiple microservices.
- When cross-cutting concerns should be handled centrally.
- When you need to hide internal service topology from clients.
- When you need protocol translation or response aggregation.

## When Not to Use

- When the system has a single service or a simple monolith.
- When adding a gateway would create a single point of failure without redundancy.
- When the gateway is at risk of becoming a bottleneck or a central monolith.
- When service-to-service communication does not need a client-facing entry point.

## Pros

1. Single entry point simplifies client code.
2. Centralizes authentication, rate limiting, logging, and TLS termination.
3. Hides internal service structure.
4. Supports API versioning and protocol translation.

## Cons

1. Can become a bottleneck or single point of failure if not replicated.
2. Adds an extra network hop and latency.
3. Can become a god service if business logic is added to it.
4. Requires careful operational monitoring.

## Structure

```mermaid
classDiagram
    class Client
    class ApiGateway {
        -Authenticator authenticator
        -Map routes
        +route(String prefix, BackendService service) void
        +handle(String path, String token) String
    }
    class Authenticator {
        <<interface>>
        +verify(String token) void
    }
    class BackendService {
        <<interface>>
        +handle(String path) String
    }
    class OrderService {
        +handle(String path) String
    }
    class UserService {
        +handle(String path) String
    }
    Client --> ApiGateway : sends request
    ApiGateway --> Authenticator : authenticates
    ApiGateway --> BackendService : routes
    BackendService <|.. OrderService
    BackendService <|.. UserService
```

```mermaid
sequenceDiagram
    participant Client
    participant Gateway as ApiGateway
    participant Auth as Authenticator
    participant Orders as OrderService
    Client->>Gateway: GET /orders/42 with token
    Gateway->>Auth: verify(token)
    Auth-->>Gateway: allowed
    Gateway->>Gateway: apply rate limit and routing
    Gateway->>Orders: handle("/orders/42")
    Orders-->>Gateway: order JSON
    Gateway-->>Client: 200 OK with order
```

## Code Example (Java)

### Gateway Collaborators

```java
public interface Authenticator {
    void verify(String token);
}

public interface BackendService {
    String handle(String path);
}
```

### API Gateway

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class ApiGateway {
    private final Authenticator authenticator;
    private final Map<String, BackendService> routes = new LinkedHashMap<>();

    public ApiGateway(Authenticator authenticator) {
        this.authenticator = authenticator;
    }

    public void route(String prefix, BackendService service) {
        routes.put(prefix, service);
    }

    public String handle(String path, String token) {
        authenticator.verify(token);

        for (Map.Entry<String, BackendService> route : routes.entrySet()) {
            if (path.startsWith(route.getKey())) {
                return route.getValue().handle(path);
            }
        }
        throw new IllegalArgumentException("No route for path: " + path);
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        ApiGateway gateway = new ApiGateway(token -> {
            if (!"valid-token".equals(token)) {
                throw new SecurityException("Unauthorized");
            }
        });

        gateway.route("/orders", path -> "Order details for " + path);
        gateway.route("/users", path -> "User details for " + path);

        System.out.println(gateway.handle("/orders/42", "valid-token"));
    }
}
```

## Concerns to Keep Out of the Gateway

A gateway should route and apply cross-cutting policies, but business rules should stay in the services. Otherwise the gateway becomes a distributed monolith.

## Related Patterns

- **Facade** simplifies access to a subsystem; API Gateway is a distributed facade for microservices.
- **Proxy** controls access to a single object; API Gateway acts as a proxy for many services.
- **Service Registry** helps the gateway discover service instances.
- **Circuit Breaker** and **Retry** can protect gateway-to-service calls.
- **Backend for Frontend (BFF)** is a client-specific gateway variant.
- **Load Balancer** distributes traffic among service instances behind the gateway.
