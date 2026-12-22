# Compensating Transaction Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Undo the work performed by a sequence of steps when one step fails, restoring consistency without relying on distributed transactions.

In a saga, each step has a compensating action that semantically reverses its effect. If a later step fails, the saga runs compensations for completed steps in reverse order.

## Problem

Long-running workflows often span multiple services or data stores. Distributed transactions such as two-phase commit are expensive, fragile, and poorly supported. Yet a failure halfway through a workflow can leave data inconsistent: an order is created and payment is charged, but shipping cannot be arranged.

Compensating transactions restore consistency through explicit undo steps rather than holding locks until the workflow finishes.

## When to Use

- When a workflow spans multiple services, queues, or data stores.
- When distributed transactions are unavailable or too costly.
- When each step can be reversed by a meaningful compensating action.
- When eventual consistency is acceptable.

## When Not to Use

- When operations cannot be meaningfully undone.
- When strong, immediate consistency is required.
- When compensating actions would cause harmful side effects.
- When the workflow runs inside a single local database transaction.

## Pros

1. Works across services and heterogeneous data stores.
2. Avoids long-held locks and the cost of distributed transactions.
3. Makes failure recovery explicit and testable.
4. Supports long-running, eventual-consistency workflows.

## Cons

1. Compensations are not true rollbacks; state may be observed briefly.
2. Requires designing and testing an undo for every step.
3. Non-idempotent compensations can cause inconsistency if retried.
4. Failure of a compensation itself needs manual or policy handling.

## Structure

```mermaid
flowchart TD
    A["Step 1: create order"] --> B["Step 2: charge payment"]
    B --> C["Step 3: reserve inventory"]
    C --> D["Step 4: arrange shipping"]
    B -.->|"failure later"| CB["Compensate: refund payment"]
    C -.->|"failure later"| CC["Compensate: release inventory"]
    A -.->|"failure later"| CA["Compensate: cancel order"]
    D --> E["Workflow complete"]
```

```mermaid
sequenceDiagram
    participant Saga
    participant Orders
    participant Payments
    participant Inventory
    Saga->>Orders: create order
    Orders-->>Saga: order created
    Saga->>Payments: charge payment
    Payments-->>Saga: charged
    Saga->>Inventory: reserve stock
    Inventory-->>Saga: reservation failed
    Saga->>Payments: refund payment
    Payments-->>Saga: refunded
    Saga->>Orders: cancel order
    Orders-->>Saga: cancelled
    Note over Saga: Workflow marked as failed
```

## Example (Java)

```java
import java.util.ArrayList;
import java.util.List;

public class SagaOrchestrator {
    public void execute(List<Runnable> steps, List<Runnable> compensations) {
        List<Runnable> completed = new ArrayList<>();
        try {
            for (int i = 0; i < steps.size(); i++) {
                steps.get(i).run();
                completed.add(compensations.get(i));
            }
        } catch (RuntimeException e) {
            System.out.println("Step failed: " + e.getMessage());
            for (int i = completed.size() - 1; i >= 0; i--) {
                completed.get(i).run();
            }
            throw e;
        }
    }
}
```

Compensations must be idempotent and retryable, because messages can be redelivered. Record saga state durably so recovery can resume or compensate after a crash. Choreography and orchestration are both valid ways to coordinate steps.

## Related Patterns

- **Saga** coordinates a sequence of local transactions with compensations.
- **Outbox** reliably publishes the events that drive or record saga steps.
- **Retry** handles transient failures; Compensating Transaction handles business failures.
- **Queue-Based Load Leveling** decouples asynchronous workflow steps.
- **Circuit Breaker** can stop a workflow from attempting an unhealthy dependency.
- **Idempotent Consumer** makes compensations safe when messages repeat.
