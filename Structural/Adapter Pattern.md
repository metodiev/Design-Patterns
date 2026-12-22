# Adapter Pattern

Adapter is a structural design pattern which is used to convert the interface contract of one class to be compatible with another.

This "conversion" can take two different elements into account:

1. The Adapter can convert source data into formats that the client can understand.
2. The Adapter can help objects with different (or incompatible) interfaces collaborate.

For example, a legacy `Rectangle` may be described with `(x, y, width, height)`, while the new interface expects `(x1, y1, x2, y2)`. The Adapter receives the legacy values, converts them, and calls the new `Rectangle` interface.

## Intent

Convert the interface of a class into another interface the client expects. Adapter lets classes work together that otherwise could not because of incompatible interfaces.

## Structure

```mermaid
classDiagram
    class Client
    class Target {
        <<interface>>
        +request() void
    }
    class Adapter {
        -Adaptee adaptee
        +request() void
    }
    class Adaptee {
        +specificRequest() void
    }
    Client --> Target : uses
    Target <|.. Adapter
    Adapter --> Adaptee : delegates to
```

```mermaid
sequenceDiagram
    participant Client
    participant Adapter
    participant Adaptee as LegacyPaymentService
    Client->>Adapter: pay(100.0)
    Adapter->>Adaptee: makePayment(100.0)
    Adaptee-->>Adapter: legacy payment result
    Adapter-->>Client: payment completed
```

### Object Adapter vs Class Adapter

The diagram above shows an **object adapter**, which uses composition. A **class adapter** uses multiple inheritance (rare in Java, where only one class can be extended, though interfaces can be implemented):

```mermaid
classDiagram
    class Target {
        <<interface>>
        +request() void
    }
    class ClassAdapter {
        +request() void
    }
    class Adaptee {
        +specificRequest() void
    }
    Target <|.. ClassAdapter : implements
    Adaptee <|-- ClassAdapter : extends
```

## When to use

1. Use the Adapter pattern when you have an existing class or contract that you want to reuse, but its interface isn't compatible with the rest of your code.
2. Use it when integrating third-party libraries, legacy code, or external services without polluting your domain model.

## When not to use

1. When your system is very time-sensitive, because wrapping the Adaptee creates an extra call layer and adds a small overhead.
2. When you control both interfaces and can simply refactor them to match.

## Pros

1. You can separate data conversion code from the main business logic of your application. This follows the Single Responsibility Principle.
2. You can introduce Adapters into your code without breaking any existing client code. This follows the Open/Closed Principle.

## Cons

1. The Adapter pattern can increase the overall complexity of your code since you introduce new interfaces and classes.
2. In some languages, extra indirection can make debugging slightly harder.


## Code

## Step 1 Target Interface
```java
public interface PaymentProcessor {
    void pay(double amount);
}
```

## Step 2 Legacy Class
```java
public class LegacyPaymentService {

    public void makePayment(double value) {
        System.out.println("Paid " + value + " using legacy system");
    }
}
```


### Step 3 Adapter

```java
public class PaymentAdapter implements PaymentProcessor {

    private final LegacyPaymentService legacyService;

    public PaymentAdapter(LegacyPaymentService legacyService) {
        this.legacyService = legacyService;
    }

    @Override
    public void pay(double amount) {
        // adapt method call
        legacyService.makePayment(amount);
    }
}

```

### Step 4 Usage, with Main Method:

```java
public class Main {
    public static void main(String[] args) {

        LegacyPaymentService legacyService = new LegacyPaymentService();

        PaymentProcessor processor = new PaymentAdapter(legacyService);

        processor.pay(100.0);
    }
}
```



## Payment Example Structure

```mermaid
classDiagram
    class Main
    class PaymentProcessor {
        <<interface>>
        +pay(double amount) void
    }
    class PaymentAdapter {
        -LegacyPaymentService legacyService
        +PaymentAdapter(LegacyPaymentService legacyService)
        +pay(double amount) void
    }
    class LegacyPaymentService {
        +makePayment(double value) void
    }
    Main ..> PaymentProcessor : uses
    Main ..> LegacyPaymentService : creates
    PaymentProcessor <|.. PaymentAdapter
    PaymentAdapter --> LegacyPaymentService : adapts
```

## Real Senior-Level Use Cases

You’ll see this pattern in:

1. External APIs
  Wrapping third-party SDKs (Stripe, PayPal, etc.)
    Keeping your domain clean
2. Microservices Integration
   Adapting different service contracts
   Version migrations (v1 → v2)
3. Data Layer
   Adapting JDBC → your domain model
   Or different DB drivers
