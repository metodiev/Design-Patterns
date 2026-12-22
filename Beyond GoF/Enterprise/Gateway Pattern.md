# Gateway Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Encapsulate access to an external system or resource behind a simple interface that the application controls, isolating third-party APIs from application code.

## Problem

Application logic that calls external SDKs, payment providers, or messaging systems directly becomes coupled to vendor APIs, hard to test, and exposed to vendor changes. A Gateway wraps the external resource behind a stable interface that you own, while an implementation adapts calls to the vendor API.

## When to Use

- When integrating with a third-party service, database, or messaging system.
- When you want a stable interface you own instead of a vendor SDK.
- When tests need a fake implementation without network calls.
- When external API details should not leak into the domain.

## When Not to Use

- When an existing client library already provides a clean, stable abstraction.
- When a single trivial call does not justify a wrapper.
- When the gateway would only pass through every method unchanged.

This differs from an API Gateway, a microservices routing component.

## Pros

1. Decouples application code from vendor APIs.
2. Makes integration points easy to stub in tests.
3. Centralizes retries, timeouts, and error translation.
4. Allows swapping providers without touching callers.

## Cons

1. Adds an interface and adapter layer.
2. Can grow into a large interface if it wraps too much.
3. Vendor concepts still leak if the interface is modeled carelessly.

## Structure

```mermaid
classDiagram
    class PaymentGateway {
        <<interface>>
        +charge(String customerId, long amountCents) PaymentResult
    }
    class StripePaymentGateway {
        -StripeClient client
        +charge(String customerId, long amountCents) PaymentResult
    }
    class FakePaymentGateway {
        +charge(String customerId, long amountCents) PaymentResult
    }
    class OrderService {
        -PaymentGateway gateway
        +checkout(Order order) PaymentResult
    }
    class StripeClient
    OrderService --> PaymentGateway : depends on abstraction
    PaymentGateway <|.. StripePaymentGateway
    PaymentGateway <|.. FakePaymentGateway
    StripePaymentGateway --> StripeClient : adapts
```

```mermaid
sequenceDiagram
    participant Service as OrderService
    participant GW as PaymentGateway
    participant Stripe as StripePaymentGateway
    participant API as Stripe API
    Service->>GW: charge("cus_1", 2500)
    GW->>Stripe: delegate to implementation
    Stripe->>API: POST /v1/charges
    API-->>Stripe: 200 OK with charge id
    Stripe-->>GW: PaymentResult(true, "ch_123")
    GW-->>Service: PaymentResult(true, "ch_123")
```

## Code Example (Java)

### Gateway Interface and Result

```java
public interface PaymentGateway {
    PaymentResult charge(String customerId, long amountCents);
}

public record PaymentResult(boolean success, String reference) {
}
```

### Vendor Adapter

```java
public class StripePaymentGateway implements PaymentGateway {
    private final StripeClient client;

    public StripePaymentGateway(StripeClient client) {
        this.client = client;
    }

    @Override
    public PaymentResult charge(String customerId, long amountCents) {
        StripeCharge charge = client.charges().create(customerId, amountCents);
        return new PaymentResult(charge.isPaid(), charge.getId());
    }
}
```

### Fake for Tests

```java
public class FakePaymentGateway implements PaymentGateway {
    @Override
    public PaymentResult charge(String customerId, long amountCents) {
        return new PaymentResult(true, "fake-reference");
    }
}
```

### Caller

```java
public class OrderService {
    private final PaymentGateway gateway;

    public OrderService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    public PaymentResult checkout(Order order) {
        return gateway.charge(order.customerId(), order.totalCents());
    }
}
```

## Related Patterns

- **Adapter** transforms one interface into another; a Gateway often uses an Adapter internally.
- **Façade** simplifies a subsystem, while a Gateway targets an external resource.
- **Data Mapper** separates domain objects from database access, complementing a Gateway.
