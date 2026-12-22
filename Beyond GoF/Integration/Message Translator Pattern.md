# Message Translator Pattern

> This pattern is an enterprise integration pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Convert a message from one format or data model into another so that systems with different representations can communicate without coupling to each other's schema.

## Problem

Integrated systems rarely share the same data model. One uses XML, another uses JSON, and a third has a different field naming convention. If each system had to understand every other system's format, changes in one schema would ripple across all participants.

A Message Translator sits between channels and maps incoming messages to the format expected by the consumer, isolating schema differences in one place.

```mermaid
flowchart LR
    A["Order Event JSON"] --> B["Message Translator"]
    B --> C["Invoice Message XML"]
```

## When to Use

- When producer and consumer use different message formats or field names.
- When you want to change a system's schema without breaking integrators.
- When messages must be adapted to a canonical internal model.
- When contract versions evolve over time.

## When Not to Use

- When all participants already share the same versioned schema.
- When a direct mapping is trivial and extra indirection adds no value.
- When real-time transformation latency is unacceptable.

## Pros

1. Isolates schema differences from business logic.
2. Allows systems to evolve independently.
3. Supports canonical models and versioned contracts.
4. Makes transformations explicit and testable.

## Cons

1. Transformation logic can become complex for rich schemas.
2. Introduces a processing step and possible data loss.
3. Mapping errors may be subtle, such as type or unit mismatches.
4. Performance overhead when transforming large volumes.

## Structure

```mermaid
classDiagram
    class Message {
        +String body
    }
    class Translator {
        <<interface>>
        +translate(Message message) Message
    }
    class JsonToXmlTranslator {
        +translate(Message message) Message
    }
    class SchemaMapper {
        +map(Map source) Map
    }
    Translator <|.. JsonToXmlTranslator
    JsonToXmlTranslator --> SchemaMapper : uses
    JsonToXmlTranslator ..> Message : produces
```

```mermaid
sequenceDiagram
    participant Producer
    participant Input as InputChannel
    participant Translator
    participant Output as OutputChannel
    participant Consumer
    Producer->>Input: send(jsonMessage)
    Input->>Translator: receive()
    Translator->>Translator: map fields and format
    Translator->>Output: send(xmlMessage)
    Output->>Consumer: receive()
```

## Code Example (Java)

```java
import java.util.Map;

public class FieldTranslator {
    public Map<String, Object> translate(Map<String, Object> source) {
        String orderId = String.valueOf(source.get("order_id"));
        Object amount = source.get("total_amount");

        return Map.of(
                "invoiceId", "INV-" + orderId,
                "amount", amount == null ? 0 : amount);
    }
}
```

## Practical Guidance

- Define a canonical model as the shared language between translators.
- Validate messages before and after translation.
- Write unit tests for each mapping rule and edge case.
- Keep translations one-directional and avoid chained translators where possible.

## Related Patterns

- **Message Channel** transports messages before and after translation.
- **Message Router** directs messages to the right translator.
- **Content Enricher** adds data that the translation needs.
- **Canonical Data Model** is the shared schema translators target.
- **Adapter** is the object-level counterpart of a translator.
