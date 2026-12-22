# Lazy Initialization Pattern

> This pattern is not one of the original Gang of Four (GoF) 23 patterns. It is a performance and lifecycle idiom used to defer expensive creation until first use.

## Intent

Defer the creation or initialization of an expensive resource until it is actually needed.

## Problem

An object may own a resource that is costly to allocate, load, or configure, such as a large report, database connection, or remote client. Eager initialization pays that cost even when the resource is never used, increasing startup time and memory consumption.

Lazy Initialization creates the resource on first access and caches it for later calls.

## When to Use

- When initialization is expensive and the value is often unused.
- When startup latency or memory usage matters.
- When an optional collaborator should be created only on demand.
- When initialization must be deferred until configuration or input is available.

## When Not to Use

- When resource creation is cheap and simplicity is more valuable.
- When eager initialization is needed to fail fast on configuration errors.
- When deterministic shutdown and resource release are required.
- When synchronization complexity would outweigh the saved work.

## Pros

1. Reduces startup time and memory usage.
2. Avoids work for resources that are never accessed.
3. Can defer initialization until its inputs are ready.
4. Keeps the cost local to the first actual use.

## Cons

1. First access can incur an unexpected latency spike.
2. Thread safety requires synchronization and careful publication.
3. Initialization failures surface later and may be harder to diagnose.
4. Adds hidden state and complexity to otherwise simple accessors.

## Structure

```mermaid
classDiagram
    class LazyReport {
        -Report report
        +getReport() Report
    }
    class Report {
        +render() void
    }
    class Client
    Client --> LazyReport : requests report
    LazyReport --> Report : creates on first access
```

```mermaid
sequenceDiagram
    participant Client
    participant Lazy as LazyReport
    participant Report as Report
    Client->>Lazy: getReport()
    alt report is null
        Lazy->>Lazy: synchronize and recheck
        Lazy->>Report: new Report()
        Report-->>Lazy: instance
        Lazy->>Lazy: store in volatile field
    end
    Lazy-->>Client: Report
    Client->>Lazy: getReport()
    Lazy-->>Client: cached Report
```

## Code Example (Java)

### Lazy Holder

```java
public final class LazyReport {
    private volatile Report report;

    public Report getReport() {
        Report result = report;
        if (result == null) {
            synchronized (this) {
                result = report;
                if (result == null) {
                    result = new Report();
                    report = result;
                }
            }
        }
        return result;
    }
}
```

### Resource and Usage

```java
public class Report {
    public Report() {
        System.out.println("Building expensive report");
    }

    public void render() {
        System.out.println("Rendering report");
    }
}

public class Main {
    public static void main(String[] args) {
        LazyReport lazy = new LazyReport();
        lazy.getReport().render(); // created on first access
        lazy.getReport().render(); // reused
    }
}
```

For stateless singletons, an initialization-on-demand holder is simpler than double-checked locking. Always publish the lazy value safely when multiple threads share the holder.

## Related Patterns

- **Singleton** often uses Lazy Initialization for its single instance.
- **Virtual Proxy** can lazily create and delegate to a real object.
- **Factory Method** can encapsulate the construction performed on first access.
- **Object Pool** pre-creates reusable resources; Lazy Initialization delays creation.
