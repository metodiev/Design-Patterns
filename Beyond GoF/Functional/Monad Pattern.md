# Monad Pattern

> This pattern is a functional programming pattern and is not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Provide a uniform way to chain computations that carry context, such as deferred effects, optionality, or errors, using a unit operation (`of`) and a bind operation (`flatMap`) while obeying the monad laws.

## Problem

When functions return wrapped values, plain mapping produces nested wrappers (`Box<Box<T>>`). Context-sensitive work, such as input/output or failure handling, then requires manual unwrapping, nested callbacks, or scattered conditionals. The result is hard to compose and easy to get wrong.

Monads solve this with `flatMap`, which applies a context-aware function and flattens the result into a single layer.

## When to Use

- When sequencing computations where each step returns a wrapped value.
- When sharing uniform composition across containers such as Option, Result, and IO.
- When separating the description of effectful work from its execution.
- When chains must satisfy left identity, right identity, and associativity.

## When Not to Use

- When a single `map` or direct method call is sufficient.
- When the team is unfamiliar with functional abstractions and readability suffers.
- When the language lacks higher-kinded types, making generic monad abstractions awkward.
- When a simple loop or normal exception flow is clearer and more direct.

## Pros

1. Uniform composition through `of` and `flatMap`.
2. Avoids nested wrappers and callback pyramids.
3. Separates effect description from execution, as in the IO monad.
4. Laws enable safe refactoring and reasoning about chains.
5. One abstraction fits optionality, errors, and effects.

## Cons

1. Java has no native higher-kinded types, limiting generic encodings.
2. Terminology and laws can intimidate newcomers.
3. Over-abstraction can make simple code obscure.
4. Lazy chains can be harder to debug and trace.

## Structure

```mermaid
classDiagram
    class Monad~T~ {
        <<interface>>
        +of(T value) Monad
        +map(Function mapper) Monad
        +flatMap(Function mapper) Monad
    }
    class IO~T~ {
        -Supplier computation
        +of(T value) IO
        +map(Function mapper) IO
        +flatMap(Function mapper) IO
        +run() T
    }
    class Client
    Monad <|.. IO
    Client ..> IO : composes
```

```mermaid
sequenceDiagram
    participant Client
    participant IO as IO
    Client->>IO: of("42")
    Client->>IO: flatMap(parse)
    Client->>IO: map(print)
    Client->>IO: run()
    IO->>IO: parse("42")
    IO->>IO: print(42)
    IO-->>Client: result
```

## Code Example (Java)

### IO Monad

```java
import java.util.function.Function;
import java.util.function.Supplier;

public final class IO<T> {
    private final Supplier<T> computation;

    private IO(Supplier<T> computation) {
        this.computation = computation;
    }

    public static <T> IO<T> of(T value) {
        return new IO<>(() -> value);
    }

    public static <T> IO<T> of(Supplier<T> supplier) {
        return new IO<>(supplier);
    }

    public <R> IO<R> map(Function<? super T, ? extends R> mapper) {
        return new IO<>(() -> mapper.apply(computation.get()));
    }

    public <R> IO<R> flatMap(Function<? super T, IO<R>> mapper) {
        return new IO<>(() -> mapper.apply(computation.get()).run());
    }

    public T run() {
        return computation.get();
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        IO<Integer> length = IO.of("Design Patterns")
                .map(String::trim)
                .map(String::length);

        IO<String> output = length.flatMap(len ->
                IO.of(() -> "Length: " + len));

        System.out.println(output.run());
    }
}
```

The implementation respects the monad laws: `of(x).flatMap(f)` equals `f(x)`, `m.flatMap(of)` equals `m`, and nested `flatMap` calls can be reassociated without changing the result.

## Related Patterns

- **Maybe/Option** is a monad for optional values.
- **Either/Result** is a monad for success or typed failure.
- **Functor** provides `map`, which every monad supports.
- **Pipeline** sequences steps; monads sequence steps that carry context.
- **Promise/Future** is a monadic container for asynchronous results.
