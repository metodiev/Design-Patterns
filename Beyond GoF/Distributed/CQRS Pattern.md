# CQRS (Command Query Responsibility Segregation) Pattern

> This pattern is an architectural/distributed pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Separate the write model (commands) from the read model (queries), allowing each side to be optimized independently.

In classic CRUD, the same model is used for reads and writes. CQRS splits that model into:

- **Command side** — handles state changes and enforces business invariants.
- **Query side** — serves read-optimized views.

## Problem

Read and write workloads usually have different shapes and scaling needs. A single domain model can become too complex when it must handle validation, transactions, and rich queries at the same time. Read-heavy systems may need denormalized views, while write-heavy systems need strict consistency around aggregates.

CQRS lets the write model focus on behavior and consistency, and the read model focus on query performance.

## When to Use

- When read and write workloads differ significantly.
- When read models need denormalized, query-specific views.
- When you already use **Event Sourcing** (CQRS is a natural companion).
- When write logic is complex and uses DDD aggregates.
- When different teams or services own read and write concerns.

## When Not to Use

- When a simple CRUD application is sufficient.
- When strong consistency between reads and writes is required everywhere.
- When the team cannot handle eventual consistency and duplicated models.
- When the added complexity outweighs the scaling or modeling benefits.

## Structure

```mermaid
classDiagram
    class Command {
        <<interface>>
    }
    class CreateOrderCommand {
        +String orderId
        +String customerId
    }
    class OrderCommandHandler {
        -OrderWriteRepository writeRepository
        -OrderEventPublisher publisher
        +handle(CreateOrderCommand command) void
    }
    class OrderWriteModel {
        -String orderId
        -String status
    }
    class OrderEventPublisher {
        <<interface>>
        +publish(OrderEvent event) void
    }
    class OrderProjection {
        +on(OrderEvent event) void
    }
    class OrderView {
        +String orderId
        +String status
    }
    class OrderQueryHandler {
        -OrderReadRepository readRepository
        +getOrder(String orderId) OrderView
    }
    class OrderReadRepository {
        <<interface>>
        +findById(String orderId) OrderView
    }
    Command <|.. CreateOrderCommand
    OrderCommandHandler --> OrderWriteModel : modifies
    OrderCommandHandler --> OrderEventPublisher : publishes
    OrderEventPublisher --> OrderProjection : feeds
    OrderProjection --> OrderReadRepository : updates
    OrderQueryHandler --> OrderReadRepository : reads
    OrderQueryHandler ..> OrderView : returns
```

```mermaid
sequenceDiagram
    participant Client
    participant CommandHandler as OrderCommandHandler
    participant WriteRepo as OrderWriteRepository
    participant Publisher as OrderEventPublisher
    participant Projection as OrderProjection
    participant ReadRepo as OrderReadRepository
    participant QueryHandler as OrderQueryHandler
    Client->>CommandHandler: handle(CreateOrderCommand)
    CommandHandler->>WriteRepo: save(order)
    CommandHandler->>Publisher: publish(OrderCreated)
    Publisher->>Projection: on(OrderCreated)
    Projection->>ReadRepo: upsert(OrderView)
    Client->>QueryHandler: getOrder(orderId)
    QueryHandler->>ReadRepo: findById(orderId)
    ReadRepo-->>QueryHandler: OrderView
    QueryHandler-->>Client: OrderView
```

## Code Example (Java)

### Commands and Query Models

```java
import java.util.HashMap;
import java.util.Map;

public record CreateOrderCommand(String orderId, String customerId) {
}

public record OrderView(String orderId, String customerId, String status) {
}

public class OrderWriteModel {
    private final String orderId;
    private final String customerId;
    private String status;

    public OrderWriteModel(String orderId, String customerId) {
        this.orderId = orderId;
        this.customerId = customerId;
        this.status = "CREATED";
    }

    public String getOrderId() {
        return orderId;
    }

    public String getCustomerId() {
        return customerId;
    }

    public String getStatus() {
        return status;
    }
}
```

### Write Side

```java
public class OrderCommandHandler {
    private final Map<String, OrderWriteModel> writeStore = new HashMap<>();
    private final Map<String, OrderView> readStore = new HashMap<>();

    public void handle(CreateOrderCommand command) {
        OrderWriteModel order = new OrderWriteModel(command.orderId(), command.customerId());
        writeStore.put(order.getOrderId(), order);

        // Simulate publishing an event and updating the projection.
        OrderView view = new OrderView(order.getOrderId(), order.getCustomerId(), order.getStatus());
        readStore.put(view.orderId(), view);
    }

    public Map<String, OrderView> readStore() {
        return readStore;
    }
}
```

### Query Side

```java
public class OrderQueryHandler {
    private final Map<String, OrderView> readStore;

    public OrderQueryHandler(Map<String, OrderView> readStore) {
        this.readStore = readStore;
    }

    public OrderView getOrder(String orderId) {
        OrderView view = readStore.get(orderId);
        if (view == null) {
            throw new IllegalArgumentException("Order not found: " + orderId);
        }
        return view;
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        OrderCommandHandler commandHandler = new OrderCommandHandler();
        commandHandler.handle(new CreateOrderCommand("order-1", "customer-42"));

        OrderQueryHandler queryHandler = new OrderQueryHandler(commandHandler.readStore());
        OrderView order = queryHandler.getOrder("order-1");
        System.out.println(order.orderId() + " " + order.status());
    }
}
```

The real-world implementation would use separate write and read databases or projections, with events or change data capture keeping the read model up to date.

## Trade-offs

CQRS introduces **eventual consistency**: after a command succeeds, the read model may not yet reflect the change. UI flows must account for this, for example by showing pending state or reading from the write side immediately after a write.

## Related Patterns

- **Event Sourcing** stores events as the source of truth and naturally feeds read projections.
- **Command** represents write requests as objects.
- **Mediator** can dispatch commands and queries to handlers.
- **Repository** is often used on the write side.
- **Saga** coordinates multi-service writes.
- **Observer** can notify projections about new events.
