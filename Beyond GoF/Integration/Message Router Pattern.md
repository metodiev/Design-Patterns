# Message Router Pattern

> This pattern is an enterprise integration pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Route each message to one or more destination channels based on its content or metadata, keeping routing logic separate from senders and receivers.

## Problem

A sender often does not know which component should handle a given message, and the right destination may depend on message content such as type, priority, or tenant. Embedding routing decisions in the sender couples it to all possible receivers and forces changes whenever routing rules change.

A Message Router consumes a message from an input channel, evaluates routing criteria, and forwards it to the appropriate output channel.

```mermaid
flowchart LR
    A["Input Channel"] --> B["Message Router"]
    B -->|"Type = ORDER"| C["Order Channel"]
    B -->|"Type = INVOICE"| D["Invoice Channel"]
    B -->|"Unknown"| E["Fallback Channel"]
```

## When to Use

- When the destination of a message depends on its content or headers.
- When you want to add or change destinations without modifying the sender.
- When a message must be dispatched to different pipelines by type or region.
- When routing rules should be centrally configured and testable.

## When Not to Use

- When there is only a single static destination.
- When the routing decision is already made by the sender and is trivial.
- When routing must be ultra-low-latency and an indirection would hurt.
- When content inspection would violate trust or security boundaries.

## Pros

1. Decouples senders from the knowledge of receivers.
2. Centralizes routing rules for visibility and testing.
3. Supports content-based and header-based dispatch.
4. Makes adding new destinations straightforward.

## Cons

1. Introduces a central component that must be reliable and scalable.
2. Routing rules can grow complex and hard to reason about.
3. Content-based routing may require parsing the payload.
4. Misrouted messages can be hard to trace without observability.

## Structure

```mermaid
classDiagram
    class Message {
        +String type
        +String payload
    }
    class Router {
        -Map rules
        +route(Message message) MessageChannel
    }
    class MessageChannel {
        <<interface>>
        +send(Message message) void
    }
    class OrderChannel
    class InvoiceChannel
    class FallbackChannel
    Router --> Message : inspects
    Router --> MessageChannel : selects
    MessageChannel <|.. OrderChannel
    MessageChannel <|.. InvoiceChannel
    MessageChannel <|.. FallbackChannel
```

```mermaid
sequenceDiagram
    participant Sender
    participant Router as MessageRouter
    participant Order as OrderChannel
    participant Fallback as FallbackChannel
    Sender->>Router: send(message)
    Router->>Router: evaluate type
    alt type is ORDER
        Router->>Order: send(message)
    else unknown type
        Router->>Fallback: send(message)
    end
    Router-->>Sender: routed
```

## Code Example (Java)

```java
import java.util.HashMap;
import java.util.Map;
import java.util.function.BiConsumer;

public class MessageRouter {
    private final Map<String, BiConsumer<String, String>> routes = new HashMap<>();
    private final BiConsumer<String, String> fallback;

    public MessageRouter(BiConsumer<String, String> fallback) {
        this.fallback = fallback;
    }

    public void register(String type, BiConsumer<String, String> handler) {
        routes.put(type, handler);
    }

    public void route(String type, String payload) {
        routes.getOrDefault(type, fallback).accept(type, payload);
    }
}
```

## Practical Guidance

- Keep routing criteria explicit and version-controlled.
- Always configure a fallback channel for unknown messages.
- Include routing decisions in logs and traces for troubleshooting.
- Prefer header-based routing when payload parsing is expensive.

## Related Patterns

- **Message Channel** carries messages into and out of the router.
- **Message Translator** normalizes messages before routing.
- **Content Filter** removes unneeded fields before dispatch.
- **Message Filter** selects a single destination versus routing to many.
- **Idempotent Receiver** protects destination handlers from duplicates.
