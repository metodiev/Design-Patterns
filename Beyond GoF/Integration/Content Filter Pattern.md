# Content Filter Pattern

> This pattern is an enterprise integration pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Remove unneeded fields or items from a message so that downstream consumers receive only the information relevant to them.

## Problem

Messages often carry more data than a given consumer needs, either because the producer sends a complete record or because several consumers share a channel. Forwarding everything wastes bandwidth, exposes sensitive data, and forces consumers to ignore fields they never use. It also makes the message contract harder to understand.

A Content Filter strips irrelevant fields or reduces the message to a subset before passing it on.

```mermaid
flowchart LR
    A["Full Order Message"] --> B["Content Filter"]
    B --> C["Reduced Message: id, total"]
    B --> D["Dropped: internalNotes, cost"]
```

## When to Use

- When a consumer needs only a subset of the message fields.
- When removing sensitive or internal data before external delivery.
- When messages are large and bandwidth matters.
- When you want a clean, tailored contract per consumer.

## When Not to Use

- When all consumers need the full message.
- When the message is already small and targeted.
- When field selection rules would be as complex as the payload.
- When future consumers might need the removed fields and filtering cannot be undone.

## Pros

1. Reduces bandwidth and message size.
2. Improves privacy by removing sensitive fields.
3. Gives consumers a focused, clearer contract.
4. Prevents accidental reliance on internal fields.

## Cons

1. Adds a processing component to the pipeline.
2. Filtering rules must be maintained as schemas change.
3. Removed data cannot be recovered downstream.
4. Can hide useful context that consumers later need.

## Structure

```mermaid
classDiagram
    class Message {
        +Map fields
    }
    class ContentFilter {
        -List allowedFields
        +filter(Message message) Message
    }
    class MessageChannel {
        <<interface>>
        +send(Message message) void
    }
    ContentFilter --> Message : reduces
    ContentFilter --> MessageChannel : forwards
```

```mermaid
sequenceDiagram
    participant Producer
    participant Filter as ContentFilter
    participant Consumer
    Producer->>Filter: send(fullMessage)
    Filter->>Filter: keep allowed fields
    Filter->>Consumer: send(filteredMessage)
    Consumer-->>Filter: consumed
```

## Code Example (Java)

```java
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.Set;

public class ContentFilter {
    private final Set<String> allowedFields;

    public ContentFilter(Set<String> allowedFields) {
        this.allowedFields = allowedFields;
    }

    public Map<String, Object> filter(Map<String, Object> message) {
        Map<String, Object> result = new LinkedHashMap<>();
        for (String field : allowedFields) {
            if (message.containsKey(field)) {
                result.put(field, message.get(field));
            }
        }
        return result;
    }
}
```

## Practical Guidance

- Define allow-lists rather than deny-lists for sensitive data.
- Version filtered contracts so consumers know what to expect.
- Consider filtering at the producer when the consumer is known.
- Test that required fields are never accidentally dropped.

## Related Patterns

- **Content Enricher** is the complementary pattern that adds data.
- **Message Translator** changes format rather than removing data.
- **Message Router** can direct filtered messages to a consumer.
- **Message Filter** decides whether to pass a message at all.
- **Data Transfer Object** is often the carrier that filters shape.
