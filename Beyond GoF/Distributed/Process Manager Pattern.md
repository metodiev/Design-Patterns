# Process Manager Pattern

> This pattern is a distributed workflow orchestration pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Coordinate a long-running business process by maintaining explicit state and reacting to events, issuing commands to services until the process reaches a terminal state.

## Problem

A business process often spans several services: an order must be paid, inventory reserved, and a shipment scheduled. With plain event choreography, no component knows the overall state, adding steps becomes risky, and a crash can leave the workflow stuck. Direct synchronous calls couple one service to the whole flow and cannot survive restarts or long waits.

A process manager models the workflow as a state machine, correlates events by a business key, persists its state, and decides the next command.

## When to Use

- When a business process spans multiple services and lasts a long time.
- When steps depend on events or responses from other services.
- When the process must survive restarts, timeouts, and retries.
- When operators need central visibility and control over the flow.

## When Not to Use

- When the operation fits inside a single service.
- When a simple linear flow with clear events is sufficient with choreography.
- When the interaction is synchronous request-response with no long-lived state.

## Pros

1. Centralizes workflow logic and state.
2. Recovers from crashes by reloading persisted state.
3. Easy to inspect, monitor, and change the process flow.

## Cons

1. Adds a component and a state store to operate.
2. Can become a bottleneck or a single point of failure.
3. Tempts developers to leak domain logic into the manager.
4. Couples the manager to service events and commands.

## Structure

```mermaid
classDiagram
    class OrderFulfillmentProcess {
        -String processId
        -ProcessState state
        -ProcessStore store
        -CommandGateway gateway
        +handle(Event event) void
        +onTimeout(String processId) void
    }
    class ProcessState {
        <<enumeration>>
        CREATED
        PAYMENT_PENDING
        SHIPMENT_PENDING
        COMPLETED
        CANCELLED
    }
    class ProcessStore {
        <<interface>>
        +load(String processId) ProcessState
        +save(String processId, ProcessState state) void
    }
    class CommandGateway {
        <<interface>>
        +send(Command command) void
    }
    OrderFulfillmentProcess --> ProcessState
    OrderFulfillmentProcess --> ProcessStore
    OrderFulfillmentProcess --> CommandGateway : sends
```

```mermaid
stateDiagram-v2
    state "Created" as Created
    state "Awaiting Payment" as AwaitingPayment
    state "Awaiting Shipment" as AwaitingShipment
    state "Completed" as Completed
    state "Cancelled" as Cancelled
    [*] --> Created
    Created --> AwaitingPayment : OrderPlaced
    AwaitingPayment --> AwaitingShipment : PaymentCaptured
    AwaitingPayment --> Cancelled : PaymentFailed
    AwaitingShipment --> Completed : ShipmentDispatched
    AwaitingShipment --> Cancelled : ShipmentFailed
    Completed --> [*]
    Cancelled --> [*]
```

## Example (Java)

```java
public class OrderFulfillmentProcess {
    private final String processId;
    private ProcessState state = ProcessState.CREATED;
    private final ProcessStore store;
    private final CommandGateway gateway;

    public OrderFulfillmentProcess(String processId, ProcessStore store, CommandGateway gateway) {
        this.processId = processId;
        this.store = store;
        this.gateway = gateway;
    }

    public void onOrderPlaced(String orderId) {
        transition(ProcessState.PAYMENT_PENDING);
        gateway.send(new CapturePayment(orderId));
    }

    public void onPaymentCaptured(String orderId) {
        transition(ProcessState.SHIPMENT_PENDING);
        gateway.send(new ScheduleShipment(orderId));
    }

    private void transition(ProcessState next) {
        state = next;
        store.save(processId, state);
    }
}
```

## Related Patterns

- **Saga** is closely related but focuses on transactions with compensating actions; a process manager is the orchestration form.
- **State** models the lifecycle transitions explicitly.
- **Event Bus** delivers events to the process manager.
- **Idempotent Consumer** makes repeated events safe.
