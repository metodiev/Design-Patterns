# Saga Pattern

> This pattern is a distributed transaction pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Manage a business transaction that spans multiple services as a sequence of local transactions. If a step fails, the saga executes compensating transactions to undo the completed steps.

## Problem

In a microservices architecture, each service typically owns its own database. A single business operation, such as placing an order, may need to reserve inventory, charge payment, and create a shipment in different services.

Traditional distributed transactions (two-phase commit) are often impractical for microservices because they require tight coupling, long-held locks, and high availability of a coordinator. The Saga pattern replaces one global transaction with a sequence of local transactions and compensations.

## Two Styles

### Choreography

Services publish events and other services react. There is no central coordinator.

```mermaid
sequenceDiagram
    participant Order as Order Service
    participant Inventory as Inventory Service
    participant Payment as Payment Service
    Order->>Inventory: OrderCreated event
    Inventory->>Payment: InventoryReserved event
    Payment->>Order: PaymentCharged event
```

### Orchestration

A central saga orchestrator tells each service what to do and handles compensation on failure.

```mermaid
sequenceDiagram
    participant Client
    participant Saga as OrderSaga
    participant Inventory as Inventory Service
    participant Payment as Payment Service
    participant Shipping as Shipping Service
    Client->>Saga: placeOrder(orderId)
    Saga->>Inventory: reserve(orderId)
    Inventory-->>Saga: reserved
    Saga->>Payment: charge(orderId)
    alt payment fails
        Payment-->>Saga: error
        Saga->>Inventory: release(orderId)
        Inventory-->>Saga: released
        Saga-->>Client: order failed
    else payment succeeds
        Payment-->>Saga: charged
        Saga->>Shipping: createShipment(orderId)
        alt shipping fails
            Shipping-->>Saga: error
            Saga->>Payment: refund(orderId)
            Saga->>Inventory: release(orderId)
            Saga-->>Client: order failed and compensated
        else shipping succeeds
            Shipping-->>Saga: shipment created
            Saga-->>Client: order completed
        end
    end
```

## When to Use

- When a business operation spans multiple services or databases.
- When you need eventual consistency instead of distributed ACID transactions.
- When each step has a clear compensating action.
- When you can tolerate temporary inconsistency while the saga runs.

## When Not to Use

- When the operation fits within a single transactional boundary.
- When steps cannot be compensated reliably.
- When strict immediate consistency is required.
- When the business process is simple enough to avoid distributed transactions altogether.

## Pros

1. Enables transactions across microservices without two-phase commit.
2. Keeps services loosely coupled and independently deployable.
3. Can handle long-running business processes.
4. Compensations model real business reversals (refunds, releases).

## Cons

1. Eventual consistency must be handled by the business and UI.
2. Compensation logic is complex and can itself fail.
3. Choreography can become hard to trace; orchestration adds a central component.
4. Duplicate messages and idempotency must be handled carefully.

## Structure

```mermaid
classDiagram
    class SagaStep {
        <<interface>>
        +execute() void
        +compensate() void
    }
    class OrderSaga {
        -List steps
        +execute() void
    }
    class ReserveInventoryStep {
        +execute() void
        +compensate() void
    }
    class ChargePaymentStep {
        +execute() void
        +compensate() void
    }
    class CreateShipmentStep {
        +execute() void
        +compensate() void
    }
    OrderSaga o-- SagaStep
    SagaStep <|.. ReserveInventoryStep
    SagaStep <|.. ChargePaymentStep
    SagaStep <|.. CreateShipmentStep
```

```mermaid
flowchart TD
    A["Reserve inventory"] --> B["Charge payment"]
    B --> C["Create shipment"]
    C --> D["Saga complete"]
    B -->|"failure"| E["Compensate: release inventory"]
    C -->|"failure"| F["Compensate: refund payment"]
    F --> E
    E --> G["Saga failed"]
```

## Code Example (Java)

### Saga Step and Orchestrator

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.List;

public interface SagaStep {
    void execute();
    void compensate();
}

public class OrderSaga {
    private final List<SagaStep> steps;

    public OrderSaga(List<SagaStep> steps) {
        this.steps = steps;
    }

    public void execute() {
        Deque<SagaStep> completed = new ArrayDeque<>();
        try {
            for (SagaStep step : steps) {
                step.execute();
                completed.push(step);
            }
        } catch (RuntimeException failure) {
            while (!completed.isEmpty()) {
                try {
                    completed.pop().compensate();
                } catch (RuntimeException compensationFailure) {
                    failure.addSuppressed(compensationFailure);
                }
            }
            throw failure;
        }
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        SagaStep reserveInventory = new SagaStep() {
            @Override
            public void execute() {
                System.out.println("Inventory reserved");
            }

            @Override
            public void compensate() {
                System.out.println("Inventory released");
            }
        };

        SagaStep chargePayment = new SagaStep() {
            @Override
            public void execute() {
                System.out.println("Payment charged");
            }

            @Override
            public void compensate() {
                System.out.println("Payment refunded");
            }
        };

        SagaStep createShipment = new SagaStep() {
            @Override
            public void execute() {
                throw new RuntimeException("Shipping service unavailable");
            }

            @Override
            public void compensate() {
                System.out.println("Shipment cancelled");
            }
        };

        OrderSaga saga = new OrderSaga(List.of(reserveInventory, chargePayment, createShipment));
        try {
            saga.execute();
        } catch (RuntimeException e) {
            System.out.println("Saga failed: " + e.getMessage());
        }
    }
}
```

## Practical Guidance

- Make each step and compensation **idempotent**.
- Persist saga state so it can resume after a crash.
- Use an **outbox** pattern when publishing events reliably.
- Monitor and retry compensations; they must eventually succeed.
- Prefer orchestration when the workflow is complex and needs visibility.

## Related Patterns

- **CQRS** and **Event Sourcing** pair well with choreographed sagas based on events.
- **Compensating Transaction** is the general idea behind saga compensations.
- **Process Manager** is an orchestration-focused relative of Saga.
- **Outbox Pattern** helps reliably publish events from a service database.
- **Circuit Breaker** prevents a failing service from being called repeatedly during a saga.
