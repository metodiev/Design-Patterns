# Resequencer Pattern

> This pattern is an enterprise integration pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Reorder a stream of messages that arrive out of sequence so that downstream consumers receive them in the intended order.

## Problem

When messages are processed in parallel or routed across multiple channels, they can arrive out of order. A consumer that depends on sequence, such as applying updates in order, may corrupt state if it handles messages as they arrive. The sender cannot always guarantee ordering along every path.

A Resequencer buffers messages, orders them by a sequence identifier, and releases them in the correct order.

```mermaid
flowchart LR
    A["Message 3"] --> D["Resequencer"]
    B["Message 1"] --> D
    C["Message 2"] --> D
    D --> E["Ordered: 1, 2, 3"]
```

## When to Use

- When messages that must be ordered arrive out of sequence.
- When parallel processing breaks natural ordering.
- When a consumer requires ordered delivery to maintain correctness.
- When the stream has an explicit sequence number.

## When Not to Use

- When order does not matter for the consumer.
- When there is no reliable sequence identifier.
- When buffering delay would violate latency requirements.
- When messages may be permanently missing and stalling would block the stream.

## Pros

1. Restores intended ordering for consumers.
2. Allows parallel processing upstream.
3. Isolates ordering logic from business processing.
4. Can detect gaps and duplicates.

## Cons

1. Introduces buffering delay and memory cost.
2. A missing message can block later messages unless a timeout exists.
3. Requires a reliable sequence number.
4. Stateful and more complex to operate.

## Structure

```mermaid
classDiagram
    class Message {
        +String sequenceId
        +String payload
    }
    class Resequencer {
        -long nextExpected
        -Map buffer
        +accept(Message message) List~Message~
    }
    Resequencer --> Message : buffers and orders
```

```mermaid
sequenceDiagram
    participant Producer
    participant Reseq as Resequencer
    participant Consumer
    Producer->>Reseq: message 2
    Reseq->>Reseq: buffer 2, waiting for 1
    Producer->>Reseq: message 3
    Reseq->>Reseq: buffer 3
    Producer->>Reseq: message 1
    Reseq->>Consumer: release 1
    Reseq->>Consumer: release 2
    Reseq->>Consumer: release 3
```

## Code Example (Java)

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class Resequencer {
    private final Map<Long, String> buffer = new TreeMap<>();
    private long nextExpected = 1;

    public void accept(long sequenceId, String payload) {
        buffer.put(sequenceId, payload);
    }

    public List<String> drainOrdered() {
        List<String> ordered = new ArrayList<>();
        while (buffer.containsKey(nextExpected)) {
            ordered.add(buffer.remove(nextExpected));
            nextExpected++;
        }
        return ordered;
    }
}
```

## Practical Guidance

- Use a monotonic sequence identifier per correlation stream.
- Add a timeout so a missing message does not block indefinitely.
- Cap buffer size to protect memory.
- Combine with deduplication to handle retransmissions.

## Related Patterns

- **Aggregator** combines messages while Resequencer orders them.
- **Splitter** may cause out-of-order delivery that requires resequencing.
- **Message Channel** carries messages into the resequencer.
- **Message Router** can distribute and then recombine ordered streams.
- **Idempotent Receiver** handles duplicates introduced by reordering.
