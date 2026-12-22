# Pipe and Filter Pattern

> This pattern is an architectural pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Decompose a data-processing task into a sequence of independent **filters**, each performing one transformation, connected by **pipes** that carry data from one filter to the next.

## Problem

Large, monolithic data-processing code is hard to reuse, test, and change. Adding a transformation means editing the same routine, and steps cannot be reordered or reused in other pipelines. Systems such as compilers, stream processors, and ETL tools need composable processing steps.

## When to Use

- When data passes through several sequential transformations.
- When steps should be reusable in different pipelines.
- When processing can be streamed rather than materialized all at once.
- When filters need to be tested independently.

## When Not to Use

- When processing is interactive or event-driven with shared state.
- When steps are tightly coupled and cannot operate on independent inputs.
- When the overhead of passing data between filters dominates.
- When many filters need random access to a shared data store.

## Pros

1. Filters are small, cohesive, and reusable.
2. Easy to add, remove, or reorder filters.
3. Enables parallel and streaming processing.
4. Each filter is simple to test in isolation.
5. Clear data flow improves reasoning about the system.

## Cons

1. Data conversion between filters adds overhead.
2. Not suitable for stateful, interactive workflows.
3. Error handling and backpressure can be complex.
4. Batch-oriented filters may need all data in memory.

## Structure

```mermaid
flowchart LR
    S["Source"] -->|"raw lines"| F1["Trim Filter"]
    F1 -->|"trimmed lines"| F2["Uppercase Filter"]
    F2 -->|"normalized lines"| F3["Validate Filter"]
    F3 -->|"valid lines"| K["Sink"]
```

```mermaid
sequenceDiagram
    participant Source
    participant Trim as TrimFilter
    participant Upper as UppercaseFilter
    participant Sink
    Source->>Trim: process(line)
    Trim->>Upper: normalized line
    Upper->>Sink: output line
    Sink-->>Source: write complete
```

## Example (Java)

```java
import java.util.List;
import java.util.function.UnaryOperator;

public class Pipeline<T> {
    private final List<UnaryOperator<T>> filters;

    public Pipeline(List<UnaryOperator<T>> filters) {
        this.filters = List.copyOf(filters);
    }

    public T process(T input) {
        T current = input;
        for (UnaryOperator<T> filter : filters) {
            current = filter.apply(current);
        }
        return current;
    }
}
```

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        Pipeline<String> pipeline = new Pipeline<>(List.of(
            String::trim,
            String::toUpperCase,
            s -> s.replaceAll("\\s+", " ")
        ));

        System.out.println(pipeline.process("  hello   world  "));
    }
}
```

For streaming data, each filter can expose a `process` method that reads from an input pipe and writes to an output pipe, allowing the pipeline to run filter by filter or concurrently.

## Related Patterns

- **Chain of Responsibility** passes a request along a chain, where a handler may stop it; pipe and filter transforms the data at every stage.
- **Decorator** wraps behavior around an object, while filters are composed into a sequence.
- **Composite** can model a pipeline as a hierarchy of processing elements.
- **Builder** helps assemble pipelines step by step.
- **Strategy** allows individual filters or pipeline configurations to be selected at runtime.
- **Broker** and **Event-Driven Architecture** can deliver data to filters in asynchronous processing systems.
