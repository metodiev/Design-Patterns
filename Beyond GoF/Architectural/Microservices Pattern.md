# Microservices Pattern

> This pattern is an architectural pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Structure an application as a suite of small, independently deployable services. Each service is organized around a business capability, owns its data, and communicates with others through lightweight protocols such as HTTP or messaging.

## Problem

Monolithic applications become difficult to scale, deploy, and modify as teams grow. A change in one module requires redeploying the whole system, and scaling is limited to scaling the entire application. Large codebases slow teams down and increase the blast radius of failures.

Microservices split the system along business boundaries with clear ownership.

## When to Use

- When teams need to deploy independently and frequently.
- When different parts of the system need different scaling profiles.
- When the organization is large enough to own separate services.
- When technology heterogeneity per service is genuinely valuable.

## When Not to Use

- When the system is small or the domain is not yet understood.
- When the team lacks automation for deployment, monitoring, and testing.
- When strong consistency across modules is essential.
- When the organization cannot support distributed operations.

## Pros

1. Independent deployment and scaling per service.
2. Fault isolation limits the blast radius of failures.
3. Teams have clear ownership and autonomy.
4. Services can use different technologies where justified.
5. Smaller codebases are easier to understand.

## Cons

1. Network failures and latency are inherent to distributed calls.
2. End-to-end testing and debugging are harder.
3. Data consistency requires sagas and eventual consistency.
4. Operational overhead includes discovery, monitoring, and tracing.
5. More infrastructure and deployment complexity.

## Structure

```mermaid
flowchart LR
    C["Client"] --> G["API Gateway"]
    G --> O["Order Service"]
    G --> P["Payment Service"]
    G --> K["Catalog Service"]
    O --> ODB[("Orders DB")]
    P --> PDB[("Payments DB")]
    K --> KDB[("Catalog DB")]
    O -->|"events"| MQ["Message Broker"]
    MQ --> P
```

```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant Order as Order Service
    participant Payment as Payment Service
    Client->>Gateway: POST /orders
    Gateway->>Order: createOrder(items)
    Order->>Payment: authorize(amount)
    Payment-->>Order: approved
    Order-->>Gateway: order confirmed
    Gateway-->>Client: 201 Created
```

## Example (Java)

```java
public interface PaymentClient {
    boolean authorize(String orderId, int amount);
}
```

```java
public class OrderService {
    private final PaymentClient payments;
    private final OrderRepository repository;

    public OrderService(PaymentClient payments, OrderRepository repository) {
        this.payments = payments;
        this.repository = repository;
    }

    public String createOrder(String orderId, int amount) {
        if (!payments.authorize(orderId, amount)) {
            throw new IllegalStateException("Payment declined");
        }
        repository.save(new Order(orderId, amount));
        return orderId;
    }
}
```

```java
public class HttpPaymentClient implements PaymentClient {
    @Override
    public boolean authorize(String orderId, int amount) {
        // Send an HTTP request to the Payment Service and map the response.
        return true;
    }
}
```

## Related Patterns

- **Hexagonal Architecture** and **Clean Architecture** structure each service internally.
- **Event-Driven Architecture** connects services through asynchronous events.
- **API Gateway** and **Backends for Frontends** provide a single entry point for clients.
- **Service Discovery** and **Circuit Breaker** address discovery and resilience.
- **Saga** coordinates distributed transactions across services.
- **Client-Server** is the foundational communication model.
- **Broker** and **Pipe and Filter** can support integration and message routing.
