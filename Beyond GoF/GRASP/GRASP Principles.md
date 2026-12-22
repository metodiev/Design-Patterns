# GRASP Principles

GRASP stands for **General Responsibility Assignment Software Patterns** (also called General Responsibility Assignment Software Principles). It is a set of nine principles described by Craig Larman for assigning responsibilities to classes and objects in object-oriented design.

GRASP is not part of the Gang of Four (GoF) 23 patterns. It complements GoF patterns by answering a more fundamental question: **which class should be responsible for a piece of behavior?**

## Overview

```mermaid
flowchart TD
    G["GRASP Principles"] --> IE["Information Expert"]
    G --> CR["Creator"]
    G --> CT["Controller"]
    G --> LC["Low Coupling"]
    G --> HC["High Cohesion"]
    G --> IN["Indirection"]
    G --> PL["Polymorphism"]
    G --> PV["Protected Variations"]
    G --> PF["Pure Fabrication"]
    IE --> IE1["Give responsibility to the class with the information"]
    CR --> CR1["Create objects in the class that contains them"]
    CT --> CT1["Route system events through a controller"]
    LC --> LC1["Minimize dependencies between classes"]
    HC --> HC1["Keep related responsibilities together"]
    IN --> IN1["Use an intermediary to reduce coupling"]
    PL --> PL1["Use polymorphic behavior instead of conditionals"]
    PV --> PV1["Shield clients from variations using interfaces"]
    PF --> PF1["Create artificial classes to improve design"]
```

## The Nine GRASP Principles

| Principle | Responsibility Assignment Rule | Example |
| --- | --- | --- |
| **Information Expert** | Assign responsibility to the class that has the information needed to fulfill it. | `Order` computes `total()` from its `OrderItem` objects. |
| **Creator** | Assign object creation to the class that contains, aggregates, or closely uses the created object. | `Order` creates `OrderItem` instances. |
| **Controller** | Assign responsibility for handling a system event to a class representing the overall system or a use case. | `OrderController` handles `createOrder()` requests from the UI. |
| **Low Coupling** | Minimize dependencies between classes so changes in one class have minimal impact on others. | Depend on `PaymentMethod` instead of concrete payment classes. |
| **High Cohesion** | Keep related responsibilities in the same class and unrelated ones separate. | `Order` handles order data, not persistence. |
| **Indirection** | Introduce an intermediary to decouple components. | A repository interface sits between the service and the database. |
| **Polymorphism** | Assign behavior to types using polymorphism so that variations are handled without conditionals. | `paymentMethod.pay(amount)` works for card, PayPal, or crypto. |
| **Protected Variations** | Identify points of instability and wrap them behind a stable interface. | `OrderRepository` shields the domain from database changes. |
| **Pure Fabrication** | Invent artificial classes to achieve low coupling and high cohesion when no domain class is a good fit. | `OrderService`, `OrderRepository`, `OrderMapper`. |

## Structure Example

```mermaid
classDiagram
    class Order {
        -List items
        +addItem(OrderItem item) void
        +total() double
    }
    class OrderItem {
        -String productId
        -int quantity
        -double price
        +subtotal() double
    }
    class OrderController {
        -OrderService service
        +createOrder(List items) void
    }
    class OrderService {
        -OrderRepository repository
        +placeOrder(Order order) void
    }
    class OrderRepository {
        <<interface>>
        +save(Order order) void
    }
    class JdbcOrderRepository {
        +save(Order order) void
    }
    class PaymentMethod {
        <<interface>>
        +pay(double amount) boolean
    }
    class CardPayment {
        +pay(double amount) boolean
    }
    Order *-- OrderItem : Creator and Information Expert
    OrderController --> OrderService : Controller delegates to service
    OrderService --> OrderRepository : Indirection
    OrderRepository <|.. JdbcOrderRepository
    OrderService --> PaymentMethod : Polymorphism and Protected Variations
    PaymentMethod <|.. CardPayment
    note for OrderService "Pure Fabrication"
    note for JdbcOrderRepository "Pure Fabrication"
```

```mermaid
sequenceDiagram
    participant Client
    participant Controller as OrderController
    participant Service as OrderService
    participant Order
    participant Item as OrderItem
    participant Repo as OrderRepository
    participant Payment as PaymentMethod
    Client->>Controller: createOrder(items)
    Controller->>Service: placeOrder(order)
    Service->>Order: total()
    Order->>Item: subtotal()
    Item-->>Order: subtotal
    Order-->>Service: total
    Service->>Payment: pay(total)
    Payment-->>Service: approved
    Service->>Repo: save(order)
    Repo-->>Service: saved
    Service-->>Controller: order placed
    Controller-->>Client: confirmation
```

## Code Sketches (Java)

### Information Expert and Creator

```java
public class Order {
    private final List<OrderItem> items = new ArrayList<>();

    // Creator: Order contains OrderItem and has the data needed to create it.
    public void addItem(String productId, int quantity, double price) {
        items.add(new OrderItem(productId, quantity, price));
    }

    // Information Expert: Order knows its items and can calculate the total.
    public double total() {
        double total = 0;
        for (OrderItem item : items) {
            total += item.subtotal();
        }
        return total;
    }
}

public class OrderItem {
    private final String productId;
    private final int quantity;
    private final double price;

    public OrderItem(String productId, int quantity, double price) {
        this.productId = productId;
        this.quantity = quantity;
        this.price = price;
    }

    public double subtotal() {
        return quantity * price;
    }
}
```

### Controller and Pure Fabrication

```java
public class OrderController {
    private final OrderService service;

    public OrderController(OrderService service) {
        this.service = service;
    }

    public void createOrder(List<OrderItem> items) {
        Order order = new Order();
        for (OrderItem item : items) {
            order.addItem(item.getProductId(), item.getQuantity(), item.getPrice());
        }
        service.placeOrder(order);
    }
}

// Pure Fabrication: not a domain concept, but it improves cohesion and coupling.
public class OrderService {
    private final OrderRepository repository;
    private final PaymentMethod paymentMethod;

    public OrderService(OrderRepository repository, PaymentMethod paymentMethod) {
        this.repository = repository;
        this.paymentMethod = paymentMethod;
    }

    public void placeOrder(Order order) {
        if (!paymentMethod.pay(order.total())) {
            throw new IllegalStateException("Payment failed");
        }
        repository.save(order);
    }
}
```

### Indirection, Polymorphism, and Protected Variations

```java
public interface OrderRepository {
    void save(Order order);
}

public interface PaymentMethod {
    boolean pay(double amount);
}
```

Both interfaces protect `OrderService` from changes in persistence technology and payment providers.

## Relation to SOLID

- **SRP / High Cohesion** keep responsibilities focused.
- **OCP / Protected Variations** use interfaces to shield clients from change.
- **DIP / Indirection** make high-level modules depend on abstractions.
- **LSP / Polymorphism** allow interchangeable implementations.
- **ISP** prefers small, focused interfaces.

## Related Patterns

- [SOLID Principles](<../../Hallmarks of Good Architecture.md>)
- **Facade**, **Adapter**, **Strategy**, **Factory Method**, and **Repository** are concrete ways to apply GRASP principles.
