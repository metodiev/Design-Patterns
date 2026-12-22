# Pipeline Pattern

> This pattern is a functional programming pattern and is not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Compose a sequence of processing steps into a single reusable flow where each step transforms the data and passes it to the next step.

## Problem

Long sequences of transformations often become nested calls, temporary variables, or loops that mix control flow with step-specific logic. Such code is hard to read, hard to test step by step, and hard to reuse or reorder.

A pipeline makes each step an independent unit and composes them in a declarative, linear order.

## When to Use

- When data passes through several well-defined transformation steps.
- When parsing, validation, normalization, or enrichment must happen in order.
- When you want to test steps independently and rearrange them easily.
- When readability of a multi-step flow matters.

## When Not to Use

- When steps require complex branching, fan-out, or dynamic topology; use a workflow or graph model instead.
- When only one or two trivial operations are needed.
- When step logic is tightly coupled to shared mutable state.
- When performance requires fusing operations into a single loop.

## Pros

1. Reads as a clear, linear flow.
2. Steps are small, reusable, and independently testable.
3. Easy to insert, remove, or reorder transformations.
4. Encourages pure functions and separation of concerns.
5. Works well with streams and collection operations.

## Cons

1. Can hide behind abstractions and make stack traces harder to follow.
2. Function call and boxing overhead may affect hot paths.
3. Error handling is awkward unless steps return a monadic type such as Result.
4. Less suitable for complex branching logic.

## Structure

```mermaid
classDiagram
    class Pipeline~T~ {
        -UnaryOperator operation
        +from(UnaryOperator first) Pipeline
        +then(UnaryOperator next) Pipeline
        +apply(T input) T
    }
    class Client
    Client ..> Pipeline : builds and runs
    Pipeline ..> UnaryOperator : composes steps
```

```mermaid
sequenceDiagram
    participant Client
    participant Pipeline
    participant Trim as trimStep
    participant Lower as lowerStep
    participant Slug as slugStep
    Client->>Pipeline: from(trimStep)
    Client->>Pipeline: then(lowerStep)
    Client->>Pipeline: then(slugStep)
    Client->>Pipeline: apply("  Design Patterns  ")
    Pipeline->>Trim: apply(input)
    Trim-->>Pipeline: "Design Patterns"
    Pipeline->>Lower: apply(result)
    Lower-->>Pipeline: "design patterns"
    Pipeline->>Slug: apply(result)
    Slug-->>Pipeline: "design-patterns"
    Pipeline-->>Client: "design-patterns"
```

## Code Example (Java)

### Pipeline

```java
import java.util.function.UnaryOperator;

public final class Pipeline<T> {
    private final UnaryOperator<T> operation;

    private Pipeline(UnaryOperator<T> operation) {
        this.operation = operation;
    }

    public static <T> Pipeline<T> from(UnaryOperator<T> first) {
        return new Pipeline<>(first);
    }

    public Pipeline<T> then(UnaryOperator<T> next) {
        return new Pipeline<>(value -> next.apply(operation.apply(value)));
    }

    public T apply(T input) {
        return operation.apply(input);
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Pipeline<String> slugify = Pipeline
                .<String>from(String::trim)
                .then(String::toLowerCase)
                .then(value -> value.replaceAll("\\s+", "-"));

        String slug = slugify.apply("  Design Patterns  ");
        System.out.println(slug);
    }
}
```

## Related Patterns

- **Chain of Responsibility** passes a request along handlers but may stop at one that handles it.
- **Decorator** wraps an object to add behavior, whereas a pipeline composes value transformations.
- **Monad** sequences steps that carry context such as failure or effects.
- **Builder** assembles a configuration step by step in a fluent style.
- **Functor** maps values inside containers and is often used within pipeline steps.
