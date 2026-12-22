# Either Result Pattern

> This pattern is a functional programming pattern and is not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Model a computation that either succeeds with a value (`Ok`/`Right`) or fails with an error (`Err`/`Left`), making both outcomes explicit and composable.

## Problem

Methods that can fail have several poor options: throwing exceptions hides failure paths from the type, returning `null` loses the reason, and returning a sentinel value is error-prone.

Either/Result represents failure as data, so callers handle both cases and can chain steps that stop at the first error.

## When to Use

- When an operation can fail and the caller must know why.
- When you want explicit, typed error handling for expected failures.
- When composing validation or parsing steps that should short-circuit.

## When Not to Use

- When the error is truly exceptional and should propagate to a global handler.
- When a simple boolean or optional result is enough to express the outcome.

## Pros

1. Makes success and failure explicit in the type.
2. Preserves error details without exceptions.
3. Composes with `map` and `flatMap`, stopping at the first error.

## Cons

1. Adds boilerplate and generics for simple cases.
2. Error handling can become verbose if every call must be unwrapped.

## Structure

```mermaid
classDiagram
    class Result~T~ {
        <<interface>>
        +ok(T value) Result
        +err(String error) Result
        +map(Function mapper) Result
        +flatMap(Function mapper) Result
        +orElse(T fallback) T
    }
    class Ok~T~ {
        -T value
        +map(Function mapper) Result
        +flatMap(Function mapper) Result
        +orElse(T fallback) T
    }
    class Err~T~ {
        -String error
        +map(Function mapper) Result
        +flatMap(Function mapper) Result
        +orElse(T fallback) T
    }
    Result <|.. Ok
    Result <|.. Err
```

```mermaid
sequenceDiagram
    participant Client
    participant Parser as InputParser
    participant Result as Result
    Client->>Parser: parse("abc")
    alt invalid input
        Parser-->>Client: Err("invalid number")
        Client->>Result: map(Double::sqrt)
        Result-->>Client: Err preserved
    else valid input
        Parser-->>Client: Ok(42.0)
        Client->>Result: map(Double::sqrt)
        Result-->>Client: Ok(6.48)
    end
```

## Code Example (Java)

```java
import java.util.function.Function;

public sealed interface Result<T> permits Result.Ok, Result.Err {
    static <T> Result<T> ok(T value) {
        return new Ok<>(value);
    }

    static <T> Result<T> err(String error) {
        return new Err<>(error);
    }

    <R> Result<R> map(Function<? super T, ? extends R> mapper);

    <R> Result<R> flatMap(Function<? super T, ? extends Result<R>> mapper);

    T orElse(T fallback);

    record Ok<T>(T value) implements Result<T> {
        @Override
        public <R> Result<R> map(Function<? super T, ? extends R> mapper) {
            return ok(mapper.apply(value));
        }

        @Override
        public <R> Result<R> flatMap(Function<? super T, ? extends Result<R>> mapper) {
            return mapper.apply(value);
        }

        @Override
        public T orElse(T fallback) {
            return value;
        }
    }

    record Err<T>(String error) implements Result<T> {
        @Override
        public <R> Result<R> map(Function<? super T, ? extends R> mapper) {
            return err(error);
        }

        @Override
        public <R> Result<R> flatMap(Function<? super T, ? extends Result<R>> mapper) {
            return err(error);
        }

        @Override
        public T orElse(T fallback) {
            return fallback;
        }
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Result<String> message = Result.<Integer>err("not a number")
                .map(number -> "Value: " + number)
                .flatMap(text -> Result.ok(text.toUpperCase()));
        System.out.println(message.orElse("Invalid input"));
    }
}
```

## Related Patterns

- **Maybe/Option** represents absence without an error reason.
- **Monad** is the abstraction behind `flatMap`-based error short-circuiting.
- **Functor** is the abstraction behind `map`.
