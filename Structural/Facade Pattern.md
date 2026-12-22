# Facade Pattern

## Intent

Provide a unified, simplified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use.

## Problem

A complex subsystem usually consists of many classes that must be instantiated, configured, and called in a specific order. Client code that talks to all of those classes becomes tightly coupled to the subsystem, hard to read, and brittle when the subsystem changes.

The Facade pattern hides that complexity behind a single class that exposes only the operations clients actually need.

## When to Use

- When you need a simple interface to a complex subsystem.
- When you want to decouple client code from subsystem classes.
- When you want to layer your application and define entry points for each layer.
- When you need to wrap a third-party library or legacy subsystem behind a clean API.

## When Not to Use

- When clients need fine-grained access to the subsystem and a facade would hide necessary flexibility.
- When the subsystem is already simple and a facade would add unnecessary indirection.
- When the facade would become a god object that accumulates unrelated responsibilities.

## Pros

1. You can isolate client code from the complexity of a subsystem.
2. It promotes loose coupling and the **Law of Demeter**.
3. It provides a clear entry point for a subsystem or layer.
4. It can be used to reduce dependencies when refactoring legacy code.

## Cons

1. A facade can become a god object that is coupled to many parts of the application.
2. It may become an unnecessary extra layer if the subsystem is already simple.
3. It can hide functionality that advanced clients may need.

## Structure

```mermaid
classDiagram
    class Client
    class Facade {
        +simpleOperation() void
    }
    class SubsystemA {
        +operationA() void
    }
    class SubsystemB {
        +operationB() void
    }
    class SubsystemC {
        +operationC() void
    }
    Client --> Facade : calls
    Facade --> SubsystemA : delegates
    Facade --> SubsystemB : delegates
    Facade --> SubsystemC : delegates
```

```mermaid
sequenceDiagram
    participant Client
    participant Facade as OrderFacade
    participant Inventory as InventoryService
    participant Payment as PaymentService
    participant Shipping as ShippingService
    Client->>Facade: placeOrder(order)
    Facade->>Inventory: reserve(order)
    Inventory-->>Facade: reserved
    Facade->>Payment: charge(order)
    Payment-->>Facade: paid
    Facade->>Shipping: ship(order)
    Shipping-->>Facade: tracking number
    Facade-->>Client: OrderResult
```

## Design Considerations

1. Identify the common use cases that clients need from the subsystem.
2. Keep the facade interface small and task-oriented.
3. Do not expose subsystem details through the facade's method signatures.
4. Decide whether the facade should be a Singleton or an injected dependency.
5. Allow advanced clients to bypass the facade and use subsystem classes directly when needed.
6. Keep facade methods cohesive; split into multiple facades if a facade grows too large.

## Code Example (Java)

### Subsystem Classes

```java
public class InventoryService {
    public boolean reserve(String productId, int quantity) {
        System.out.println("Reserving " + quantity + " unit(s) of " + productId);
        return true;
    }
}

public class PaymentService {
    public boolean charge(String customerId, double amount) {
        System.out.println("Charging " + amount + " to customer " + customerId);
        return true;
    }
}

public class ShippingService {
    public String ship(String productId, String address) {
        System.out.println("Shipping " + productId + " to " + address);
        return "TRACK-" + System.currentTimeMillis();
    }
}
```

### Facade

```java
public class OrderFacade {
    private final InventoryService inventory;
    private final PaymentService payment;
    private final ShippingService shipping;

    public OrderFacade() {
        this.inventory = new InventoryService();
        this.payment = new PaymentService();
        this.shipping = new ShippingService();
    }

    public String placeOrder(String customerId, String productId, int quantity,
                             double amount, String address) {
        if (!inventory.reserve(productId, quantity)) {
            throw new IllegalStateException("Product is out of stock");
        }

        if (!payment.charge(customerId, amount)) {
            throw new IllegalStateException("Payment failed");
        }

        return shipping.ship(productId, address);
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        OrderFacade facade = new OrderFacade();
        String trackingNumber = facade.placeOrder(
                "customer-42", "laptop", 1, 1299.99, "123 Main St");
        System.out.println("Order shipped: " + trackingNumber);
    }
}
```

```mermaid
classDiagram
    class OrderFacade {
        -InventoryService inventory
        -PaymentService payment
        -ShippingService shipping
        +placeOrder(String customerId, String productId, int quantity, double amount, String address) String
    }
    class InventoryService {
        +reserve(String productId, int quantity) boolean
    }
    class PaymentService {
        +charge(String customerId, double amount) boolean
    }
    class ShippingService {
        +ship(String productId, String address) String
    }
    OrderFacade --> InventoryService
    OrderFacade --> PaymentService
    OrderFacade --> ShippingService
```

## Related Patterns

- **Adapter** changes an interface to match what a client expects; Facade simplifies a whole subsystem.
- **Abstract Factory** can be used to create subsystem objects that a Facade uses.
- **Mediator** centralizes communication between components; Facade centralizes access to a subsystem.
- **Singleton** is often used when there should be a single facade instance.
- **Proxy** controls access to a single object; Facade coordinates access to many objects.
