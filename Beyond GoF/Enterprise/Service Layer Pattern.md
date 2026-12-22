# Service Layer Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Define an application's boundary with a layer of services that establishes a set of available operations and coordinates the application's response in each operation.

A Service Layer encapsulates application use cases, coordinates domain objects, repositories, transactions, and external gateways, and exposes a clean API to clients such as controllers, message consumers, or other systems.

## Problem

If presentation or integration code calls domain objects directly, application workflows become scattered across controllers and UI handlers. Business operations become hard to find, reuse, transact, and test.

The Service Layer centralizes application logic for each use case and provides a clear boundary between the outside world and the domain model.

## When to Use

- When multiple clients (web, CLI, messaging) need to perform the same application operations.
- When use cases involve multiple domain objects, repositories, or external services.
- When you need explicit transaction boundaries.
- When you want to expose a coarse-grained API instead of leaking domain objects.

## When Not to Use

- When the application is a simple CRUD tool with trivial logic.
- When the service would only forward calls to a repository without adding value.
- When business logic belongs in the domain model and a service would lead to an anemic domain model.

## Pros

1. Centralizes application operations and transaction boundaries.
2. Decouples clients from domain and persistence details.
3. Makes use cases easy to test and reuse.
4. Provides a clear place for orchestration, authorization, and DTO mapping.

## Cons

1. Adds another layer and more classes.
2. Can become a procedural transaction script if business logic is not kept in the domain model.
3. Services can grow into large god classes if not split by cohesive use cases.

## Structure

```mermaid
classDiagram
    class OrderService {
        -InventoryService inventory
        -PaymentGateway payment
        -OrderRepository orders
        +placeOrder(String customerId, String productId, int quantity) OrderResult
    }
    class InventoryService {
        <<interface>>
        +reserve(String productId, int quantity) boolean
    }
    class PaymentGateway {
        <<interface>>
        +charge(String customerId, double amount) boolean
    }
    class OrderRepository {
        <<interface>>
        +save(Order order) void
    }
    class Order {
        -long id
        -String customerId
        -double total
    }
    class Client
    Client --> OrderService : calls use case
    OrderService --> InventoryService
    OrderService --> PaymentGateway
    OrderService --> OrderRepository
    OrderRepository --> Order
```

```mermaid
sequenceDiagram
    participant Client
    participant Service as OrderService
    participant Inventory as InventoryService
    participant Payment as PaymentGateway
    participant Repo as OrderRepository
    Client->>Service: placeOrder(customerId, productId, quantity)
    Service->>Inventory: reserve(productId, quantity)
    Inventory-->>Service: reserved
    Service->>Payment: charge(customerId, amount)
    Payment-->>Service: approved
    Service->>Repo: save(order)
    Repo-->>Service: saved
    Service-->>Client: OrderResult
```

## Code Example (Java)

### Collaborator Interfaces

```java
public interface InventoryService {
    boolean reserve(String productId, int quantity);
}

public interface PaymentGateway {
    boolean charge(String customerId, double amount);
}

public interface OrderRepository {
    void save(Order order);
}
```

### Domain Object

```java
public class Order {
    private final String customerId;
    private final String productId;
    private final int quantity;
    private final double total;

    public Order(String customerId, String productId, int quantity, double total) {
        this.customerId = customerId;
        this.productId = productId;
        this.quantity = quantity;
        this.total = total;
    }
}
```

### Service Layer

```java
public class OrderService {
    private final InventoryService inventory;
    private final PaymentGateway payment;
    private final OrderRepository repository;

    public OrderService(InventoryService inventory,
                        PaymentGateway payment,
                        OrderRepository repository) {
        this.inventory = inventory;
        this.payment = payment;
        this.repository = repository;
    }

    public boolean placeOrder(String customerId, String productId,
                              int quantity, double unitPrice) {
        if (!inventory.reserve(productId, quantity)) {
            throw new IllegalStateException("Insufficient stock");
        }

        double total = quantity * unitPrice;
        if (!payment.charge(customerId, total)) {
            throw new IllegalStateException("Payment failed");
        }

        repository.save(new Order(customerId, productId, quantity, total));
        return true;
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        OrderService service = new OrderService(
                (productId, quantity) -> true,
                (customerId, amount) -> true,
                order -> System.out.println("Order saved")
        );

        service.placeOrder("customer-1", "laptop", 1, 1299.99);
    }
}
```

## Related Patterns

- **Façade** simplifies access to a subsystem; Service Layer defines the application boundary and often contains use-case orchestration.
- **Repository** provides persistence access to domain objects.
- **Unit of Work** coordinates transactional writes inside a service operation.
- **Data Transfer Object** carries data across the service boundary.
- **Command** can represent each service operation as an object.
- **Mediator** coordinates communication; Service Layer coordinates application workflows.
