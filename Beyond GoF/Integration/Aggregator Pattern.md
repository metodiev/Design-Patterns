# Aggregator Pattern

> This pattern is an enterprise integration pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Combine multiple related messages into a single message so that a downstream consumer can process the whole result at once.

## Problem

When a request is split into individual messages or sent to multiple services, the replies arrive separately and possibly out of order. A consumer that needs the complete picture must hold partial state, know when all replies have arrived, and decide how to combine them. Duplicating this logic in every consumer is error-prone.

An Aggregator collects correlated messages, waits until a completion condition is satisfied, and emits one combined message.

```mermaid
flowchart LR
    A["Reply 1"] --> D["Aggregator"]
    B["Reply 2"] --> D
    C["Reply 3"] --> D
    D --> E["Combined Response"]
```

## When to Use

- When replies to a split request must be combined.
- When responses arrive asynchronously and out of order.
- When a downstream consumer needs a single complete result.
- When you can define a clear completion condition, such as count or timeout.

## When Not to Use

- When each message is independent and needs no combination.
- When replies cannot be correlated reliably.
- When latency of waiting for the slowest reply is unacceptable.
- When responses may never arrive and no timeout strategy exists.

## Pros

1. Simplifies consumers by delivering one complete message.
2. Supports parallel processing and later combination.
3. Centralizes correlation and completion logic.
4. Can apply custom merge rules to collected results.

## Cons

1. Must maintain state until completion or timeout.
2. Completion conditions can be subtle and error-prone.
3. Slow or missing replies delay the aggregate.
4. State must be durable for reliability.

## Structure

```mermaid
classDiagram
    class Message {
        +String correlationId
        +String payload
    }
    class Aggregator {
        -Map buffers
        -int expectedCount
        +receive(Message message) void
        +emitComplete() Message
    }
    class AggregationStrategy {
        <<interface>>
        +combine(List~Message~ messages) Message
    }
    Aggregator --> Message : collects
    Aggregator --> AggregationStrategy : combines with
```

```mermaid
sequenceDiagram
    participant Worker1
    participant Worker2
    participant Agg as Aggregator
    participant Consumer
    Worker1->>Agg: reply(correlationId, part 1)
    Agg->>Agg: store in buffer
    Worker2->>Agg: reply(correlationId, part 2)
    Agg->>Agg: count equals expected
    Agg->>Consumer: send(combinedMessage)
```

## Code Example (Java)

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class Aggregator {
    private final int expectedCount;
    private final Map<String, List<String>> buffers = new HashMap<>();

    public Aggregator(int expectedCount) {
        this.expectedCount = expectedCount;
    }

    public boolean receive(String correlationId, String payload) {
        List<String> parts = buffers.computeIfAbsent(correlationId, key -> new ArrayList<>());
        parts.add(payload);
        return parts.size() == expectedCount;
    }

    public List<String> complete(String correlationId) {
        return buffers.remove(correlationId);
    }
}
```

## Practical Guidance

- Always use a correlation identifier to group messages.
- Define a clear completion condition, such as count, flag, or timeout.
- Make aggregation state durable if messages are not replayable.
- Handle timeouts by emitting partial results or a failure message.

## Related Patterns

- **Splitter** is the complementary pattern that creates the messages.
- **Resequencer** restores order before aggregation.
- **Message Router** dispatches parts to worker channels.
- **Scatter-Gather** uses an Aggregator to collect responses.
- **Message Channel** transports the correlated messages.
