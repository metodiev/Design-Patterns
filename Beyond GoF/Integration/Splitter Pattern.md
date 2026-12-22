# Splitter Pattern

> This pattern is an enterprise integration pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Break a composite message into multiple smaller messages, each of which can be processed independently by downstream components.

## Problem

Some messages contain a collection of items, such as a batch order with many line items. Different items may require different processing, routing, or pacing. Passing the whole message to one consumer forces it to unpack the collection and limits parallelism and fault isolation.

A Splitter takes a message containing multiple items and emits one message per item, optionally tagging each with correlation data so results can be reassembled.

```mermaid
flowchart LR
    A["Batch Order: 3 items"] --> B["Splitter"]
    B --> C["Item 1"]
    B --> D["Item 2"]
    B --> E["Item 3"]
```

## When to Use

- When a message contains multiple items that can be processed independently.
- When you want parallel or routed processing per item.
- When failure of one item should not fail the entire batch.
- When you plan to recombine results with an Aggregator.

## When Not to Use

- When the items must be processed atomically as a unit.
- When splitting would create excessive message overhead.
- When ordering across items must be strictly preserved.
- When downstream consumers expect a single aggregate document.

## Pros

1. Enables parallel processing of individual items.
2. Isolates failures to a single item.
3. Allows item-specific routing and translation.
4. Pairs naturally with Aggregator for response collection.

## Cons

1. Increases message count and infrastructure load.
2. Requires correlation and error tracking per item.
3. Reassembly adds complexity and state.
4. Partial processing complicates consistency.

## Structure

```mermaid
classDiagram
    class Message {
        +String correlationId
        +List items
    }
    class Splitter {
        +split(Message message) List~Message~
    }
    class ItemChannel {
        +send(Message message) void
    }
    Splitter --> Message : reads
    Splitter --> ItemChannel : emits per item
```

```mermaid
sequenceDiagram
    participant Producer
    participant Splitter
    participant Channel as ItemChannel
    participant Consumer
    Producer->>Splitter: send(batchMessage)
    loop for each item
        Splitter->>Channel: send(itemMessage)
        Channel->>Consumer: deliver(itemMessage)
        Consumer-->>Channel: processed
    end
    Splitter-->>Producer: split complete
```

## Code Example (Java)

```java
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;

public class Splitter {
    public List<Message> split(BatchOrder batch) {
        String correlationId = UUID.randomUUID().toString();
        List<Message> messages = new ArrayList<>();

        for (String item : batch.items()) {
            messages.add(new Message(correlationId, item));
        }
        return messages;
    }
}

public record BatchOrder(String orderId, List<String> items) {
}

public record Message(String correlationId, String payload) {
}
```

## Practical Guidance

- Attach a correlation identifier to each split message.
- Define how the total count is communicated, for example in a header.
- Decide how partial failures are reported and retried.
- Combine with an Aggregator when downstream replies must be combined.

## Related Patterns

- **Aggregator** recombines split results into a single message.
- **Resequencer** restores item order after parallel processing.
- **Message Router** routes each split message to the right handler.
- **Scatter-Gather** broadcasts messages and collects responses.
- **Message Channel** carries the split messages to consumers.
