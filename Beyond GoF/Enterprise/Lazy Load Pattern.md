# Lazy Load Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Defer loading of a piece of data until the moment it is actually accessed, so that objects do not carry the cost of data they may never need.

## Problem

Loading an entire object graph eagerly can be expensive. For example, listing orders may only need order summaries, yet eager loading would fetch every line item and customer for each order. Lazy Load returns a placeholder or holder that fetches the real data only on first access.

## When to Use

- When loading related data eagerly is expensive or often unnecessary.
- When navigating object graphs where many links are never inspected.
- When list screens show summary data from large tables.
- When the cost of a database round trip only matters if data is used.

## When Not to Use

- When the data is always needed, making lazy loading pure overhead.
- When too many tiny lazy loads create a severe N+1 query problem.
- When deterministic performance or a fixed query count is required.
- When caching and session lifetimes are unclear, risking detached-object errors.

## Pros

1. Avoids unnecessary database work.
2. Improves startup and list-screen performance.
3. Simplifies code that only occasionally needs related data.
4. Allows large graphs to be loaded incrementally.

## Cons

1. Can cause many small queries if used indiscriminately.
2. Runtime errors may appear when access happens outside an active session.
3. Makes performance less predictable.
4. Adds proxy or holder classes and indirection.

## Structure

```mermaid
classDiagram
    class Order {
        -long id
        -ValueHolder lineItems
        +getLineItems() List
    }
    class ValueHolder {
        -Supplier loader
        -Object value
        +get() Object
    }
    class LineItemMapper {
        +findByOrderId(long orderId) List
    }
    class LineItem
    Order *-- ValueHolder : holds lazily
    ValueHolder --> LineItemMapper : invokes on demand
    LineItemMapper ..> LineItem : loads
```

```mermaid
sequenceDiagram
    participant Client
    participant Order
    participant Holder as ValueHolder
    participant Mapper as LineItemMapper
    participant DB as Database
    Client->>Order: getLineItems()
    Order->>Holder: get()
    alt value not loaded
        Holder->>Mapper: findByOrderId(orderId)
        Mapper->>DB: SELECT id, quantity FROM line_items WHERE order_id = ?
        DB-->>Mapper: rows
        Mapper-->>Holder: LineItem list
        Holder->>Holder: cache value
    end
    Holder-->>Order: LineItem list
    Order-->>Client: LineItem list
```

## Code Example (Java)

### Value Holder

```java
import java.util.function.Supplier;

public class ValueHolder<T> {
    private Supplier<T> loader;
    private T value;

    public ValueHolder(Supplier<T> loader) {
        this.loader = loader;
    }

    public synchronized T get() {
        if (value == null) {
            value = loader.get();
            loader = null;
        }
        return value;
    }
}
```

### Lazy Order

```java
import java.util.List;

public class Order {
    private final long id;
    private final ValueHolder<List<LineItem>> lineItems;

    public Order(long id, ValueHolder<List<LineItem>> lineItems) {
        this.id = id;
        this.lineItems = lineItems;
    }

    public long getId() {
        return id;
    }

    public List<LineItem> getLineItems() {
        return lineItems.get();
    }
}
```

### Usage

```java
LineItemMapper lineItemMapper = new LineItemMapper(connection);
Order order = new Order(7, new ValueHolder<>(() -> {
    try {
        return lineItemMapper.findByOrderId(7);
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}));

// Line items are loaded only when this method is called.
List<LineItem> items = order.getLineItems();
```

## Related Patterns

- **Identity Map** resolves references to already loaded instances during lazy loading.
- **Repository** can return objects equipped with lazy references.
- **Data Mapper** supplies the loader used by the holder or proxy.
- **Virtual Proxy** and **Value Holder** are common Lazy Load implementations.
- **Ghost** is a related lazy-loading variant that loads fields on first access.
