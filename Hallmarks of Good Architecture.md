# Hallmarks of Good Architecture

1. **Loose Coupling** — weak knowledge association between components.
2. **Separation of Concerns** — breaking your architecture into tiers.
3. **Law of Demeter (LoD)** — talk only to your immediate friends.
4. **SOLID** — principles of object-oriented programming.

```mermaid
flowchart TD
    A["Good Architecture"] --> B["Loose Coupling"]
    A --> C["Separation of Concerns"]
    A --> D["Law of Demeter"]
    A --> E["SOLID"]
    E --> F["SRP"]
    E --> G["OCP"]
    E --> H["LSP"]
    E --> I["ISP"]
    E --> J["DIP"]
```

## Separation of Concerns

A layered architecture separates presentation, application, domain, and infrastructure concerns.

```mermaid
flowchart TD
    UI["Presentation Layer"] --> App["Application / Use Cases"]
    App --> Domain["Domain Model"]
    App --> Infra["Infrastructure"]
    Infra --> DB["Database"]
    Infra --> External["External APIs"]
    Domain --> Ports["Interfaces / Ports"]
    Infra -.-> Ports
```

## Loose Coupling

Loose coupling means that a component knows as little as possible about the internal details of other components. It communicates through stable interfaces instead of concrete implementations.

```mermaid
classDiagram
    class OrderService {
        -PaymentGateway gateway
        +checkout(Order order) void
    }
    class PaymentGateway {
        <<interface>>
        +charge(double amount) boolean
    }
    class StripeGateway {
        +charge(double amount) boolean
    }
    class PayPalGateway {
        +charge(double amount) boolean
    }
    OrderService --> PaymentGateway : depends on abstraction
    PaymentGateway <|.. StripeGateway
    PaymentGateway <|.. PayPalGateway
```

`OrderService` is coupled to the `PaymentGateway` interface, not to a specific payment provider. New providers can be introduced without changing `OrderService`.

## Law of Demeter (LoD)

The Law of Demeter says that a method should only call methods on:

1. Its own object.
2. Objects passed to it as parameters.
3. Objects it creates.
4. Objects held in its direct fields.

In other words: "only talk to your immediate friends".

Avoid chained navigation such as `order.getCustomer().getAddress().getCity()`. Instead, ask the object that owns the data to answer the question:

```java
// Violates the Law of Demeter
String city = order.getCustomer().getAddress().getCity();

// Better: Order exposes a meaningful operation
String city = order.getShippingCity();
```

```mermaid
classDiagram
    class Order {
        +getShippingCity() String
    }
    class Customer {
        -Address address
        +getAddress() Address
    }
    class Address {
        +getCity() String
    }
    Order --> Customer : talks to
    Customer --> Address : talks to
    note for Order "Avoid reaching through Customer to Address"
```

## SOLID Principles

1. **Single Responsibility Principle (SRP):** "There should never be more than one reason for a class to change." Each class should have only one central responsibility. See [SRP](<./SOLID/SRP.md>).
2. **Open/Closed Principle (OCP):** Software entities should be open for extension but closed for modification. See [OCP](<./SOLID/OCP.md>).
3. **Liskov Substitution Principle (LSP):** "Functions that use pointers or references to base classes must be able to use objects of derived classes without knowing it." See [LSP](<./SOLID/LSP.md>).
4. **Interface Segregation Principle (ISP):** "Clients should not be forced to depend upon interfaces that they do not use." See [ISP](<./SOLID/ISP.md>).
5. **Dependency Inversion Principle (DIP):** "Depend upon abstractions, not concretions." See [DIP](<./SOLID/DIP.md>).

```mermaid
flowchart LR
    subgraph SRP["SRP"]
        S1["One reason to change"]
    end
    subgraph OCP["OCP"]
        O1["Open for extension, closed for modification"]
    end
    subgraph LSP["LSP"]
        L1["Subtypes must be substitutable"]
    end
    subgraph ISP["ISP"]
        I1["Small, focused interfaces"]
    end
    subgraph DIP["DIP"]
        D1["Depend on abstractions"]
    end
```

## Related Reading

- [UML Diagrams](<./UML Diagrams.md>)
- [Gang of Four (GoF) story](<./Gang of Four (GoF) story .md>)
- [Design Patterns](<./README.md>)

