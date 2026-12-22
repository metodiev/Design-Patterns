# Content Enricher Pattern

> This pattern is an enterprise integration pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Augment a message with additional data from an external source so that the receiver has everything needed to process it without making extra queries.

## Problem

A message often carries only a key, such as a customer identifier, while the receiver needs more context, such as the customer's address or account status. The original sender may not have that data, or may not have access to the system that stores it. Having every receiver perform lookups duplicates logic and creates tight coupling.

A Content Enricher intercepts the message, retrieves the missing data, and appends or merges it into the message.

```mermaid
flowchart LR
    A["Order Message: customerId"] --> B["Content Enricher"]
    C["Customer Service"] --> B
    B --> D["Enriched Message: customerId, address, tier"]
```

## When to Use

- When messages are missing data needed by downstream consumers.
- When enrichment data lives in another system or service.
- When you want to avoid duplicating lookups in multiple consumers.
- When the enrichment can be cached or performed lazily.

## When Not to Use

- When the sender already can include complete data cheaply.
- When enrichment would make messages too large or bloated.
- When the extra lookup adds unacceptable latency.
- When the source data is sensitive and should not be copied onward.

## Pros

1. Keeps receivers simple by delivering complete messages.
2. Centralizes data lookup and caching.
3. Decouples the sender from data it does not own.
4. Enables consistent enrichment across consumers.

## Cons

1. Enrichment lookup can become a latency or availability bottleneck.
2. Enriched data may become stale between lookup and consumption.
3. Couples the enricher to external data sources.
4. Duplicated data in messages raises consistency and privacy concerns.

## Structure

```mermaid
classDiagram
    class Message {
        +String customerId
        +Map data
    }
    class ContentEnricher {
        -CustomerRepository repository
        +enrich(Message message) Message
    }
    class CustomerRepository {
        +findById(String id) Customer
    }
    class CustomerService {
        +findById(String id) Customer
    }
    ContentEnricher --> Message : augments
    ContentEnricher --> CustomerRepository : queries
    CustomerRepository <|.. CustomerService
```

```mermaid
sequenceDiagram
    participant Sender
    participant Enricher
    participant CustomerService
    participant Receiver
    Sender->>Enricher: send(message)
    Enricher->>CustomerService: findById(customerId)
    CustomerService-->>Enricher: customer data
    Enricher->>Enricher: merge into message
    Enricher->>Receiver: forward(enriched)
```

## Code Example (Java)

```java
import java.util.Map;

public record Customer(String id, String name, String tier) {
}

public class ContentEnricher {
    private final CustomerService customerService;

    public ContentEnricher(CustomerService customerService) {
        this.customerService = customerService;
    }

    public Map<String, Object> enrich(Map<String, Object> message) {
        String customerId = (String) message.get("customerId");
        Customer customer = customerService.findById(customerId);

        message.put("customerName", customer.name());
        message.put("customerTier", customer.tier());
        return message;
    }
}
```

## Practical Guidance

- Cache enrichment data when lookups are expensive.
- Define a fallback when the source is unavailable, such as partial enrichment.
- Avoid copying sensitive data unless the receiver is authorized to see it.
- Record which fields were enriched for traceability.

## Related Patterns

- **Message Translator** converts data, while Content Enricher adds data.
- **Message Router** may send enriched messages to different destinations.
- **Content Filter** is the complementary pattern that removes data.
- **Scatter-Gather** can enrich from multiple sources in parallel.
- **Repository** provides the lookup abstraction used for enrichment.
