# Functor Pattern

> This pattern is a functional programming pattern and is not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Define a generic `map` operation that transforms values inside a container while preserving the container's structure and context.

## Problem

Transforming wrapped values, such as an optional value, a result, a list, or a deferred computation, often duplicates traversal boilerplate and mixes mechanics with business logic. Ad-hoc mapping also risks changing the context accidentally: an empty optional must stay empty, and a failed result must stay failed.

A functor provides one lawful transformation operation that touches only the value inside the container.

## When to Use

- When you need a uniform way to transform values inside a container.
- When several container types should share the same mapping behavior.
- When you want laws to guarantee that mapping preserves structure.
- When transforming a value must not alter context, such as emptiness or failure.

## When Not to Use

- When the transformation may itself change context, such as failing or returning empty; use `flatMap` and the **Monad** pattern instead.
- When a plain assignment or loop is clearer than a container.
- When the language lacks higher-kinded types and a generic `map` abstraction adds little.
- When allocation overhead matters in performance-critical code.

## Pros

1. Provides a consistent transformation API across containers.
2. Separate traversal mechanics from transformation logic.
3. Supports Option, Result, List, Stream, and IO alike.
4. Functor laws make behavior predictable and composable.
5. Encourages small, pure transformation functions.

## Cons

1. Java's type system limits expressive functor abstractions.
2. Extra indirection can obscure simple control flow.
3. Wrapper and lambda overhead may matter in hot paths.
4. Not every structure is a lawful functor, for example mutable collections with surprising behavior.

## Structure

```mermaid
classDiagram
    class Functor~T~ {
        <<interface>>
        +map(Function mapper) Functor
    }
    class Box~T~ {
        -T value
        +map(Function mapper) Box
    }
    class Client
    Functor <|.. Box
    Client ..> Functor : transforms via map
```

```mermaid
sequenceDiagram
    participant Client
    participant BoxObj as Box
    participant OptionObj as Option
    Client->>BoxObj: new Box("hello")
    Client->>BoxObj: map(String::toUpperCase)
    BoxObj-->>Client: Box("HELLO")
    Client->>OptionObj: Option.of(3).map(double)
    OptionObj-->>Client: Some(6)
```

## Code Example (Java)

### Functor Contract

```java
import java.util.function.Function;

public interface Functor<T> {
    <R> Functor<R> map(Function<? super T, ? extends R> mapper);
}
```

### Concrete Functor

```java
public record Box<T>(T value) implements Functor<T> {
    @Override
    public <R> Box<R> map(Function<? super T, ? extends R> mapper) {
        return new Box<>(mapper.apply(value));
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Box<String> greeting = new Box<>("hello");
        Box<Integer> length = greeting.map(String::length);

        Functor<String> upper = greeting.map(String::toUpperCase);
        System.out.println(length.value());
        System.out.println(((Box<?>) upper).value());
    }
}
```

The implementation satisfies the functor laws: mapping with the identity function returns an equivalent container, and two consecutive maps equal one map of their composition.

## Related Patterns

- **Monad** extends a functor with `flatMap` for context-changing transformations.
- **Maybe/Option** is a functor whose context is presence or absence.
- **Either/Result** is a functor whose context is success or failure.
- **Lens** maps and updates focused parts of a structure.
- **Pipeline** composes value transformations in sequence.
