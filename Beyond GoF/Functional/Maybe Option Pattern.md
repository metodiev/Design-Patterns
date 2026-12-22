# Maybe Option Pattern

> This pattern is a functional programming pattern and is not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Represent an optional value as an explicit container (`Some` or `None`) so callers handle absence without `null` checks.

## Problem

Methods that may return no result often return `null`. Every caller must remember to check for `null`, and the compiler cannot enforce it. Missing a check leads to `NullPointerException` far from the source, while nested null checks obscure the main logic.

Maybe/Option makes absence part of the type, so callers must handle both cases.

## When to Use

- When a lookup or calculation can legitimately produce no value.
- When you want to eliminate `null` returns from a public API.

## When Not to Use

- When absence represents a failure that callers must inspect, including error details; use Either/Result instead.
- When every value is required and guaranteed to exist.
- When the API is internal, small, and `Optional` already communicates intent.

## Pros

1. Makes absence explicit in method signatures.
2. Prevents accidental `NullPointerException` at usage sites.
3. Composes cleanly with `map` and `flatMap`.
4. Encourages total functions and clearer domain models.

## Cons

1. Adds a wrapper type and some ceremony to simple code.
2. Generic containers can complicate APIs and serialization.
3. Overuse in fields or collections is often discouraged; reserve it for return values.

## Structure

```mermaid
classDiagram
    class Option~T~ {
        <<interface>>
        +of(T value) Option
        +empty() Option
        +map(Function mapper) Option
        +flatMap(Function mapper) Option
        +orElse(T fallback) T
    }
    class Some~T~ {
        -T value
        +map(Function mapper) Option
        +flatMap(Function mapper) Option
        +orElse(T fallback) T
    }
    class None~T~ {
        +map(Function mapper) Option
        +flatMap(Function mapper) Option
        +orElse(T fallback) T
    }
    Option <|.. Some
    Option <|.. None
```

```mermaid
sequenceDiagram
    participant Client
    participant Repo as UserRepository
    participant OptRes as Option
    Client->>Repo: findById(42)
    alt user exists
        Repo-->>Client: Some(user)
    else user missing
        Repo-->>Client: None()
    end
    Client->>OptRes: map(User::email)
    OptRes-->>Client: Option with email
```

## Code Example (Java)

### Option Type

```java
import java.util.function.Function;

public sealed interface Option<T> permits Option.Some, Option.None {
    static <T> Option<T> of(T value) {
        return value == null ? new None<>() : new Some<>(value);
    }

    static <T> Option<T> empty() {
        return new None<>();
    }

    <R> Option<R> map(Function<? super T, ? extends R> mapper);

    <R> Option<R> flatMap(Function<? super T, ? extends Option<R>> mapper);

    T orElse(T fallback);

    record Some<T>(T value) implements Option<T> {
        @Override
        public <R> Option<R> map(Function<? super T, ? extends R> mapper) {
            return Option.of(mapper.apply(value));
        }

        @Override
        public <R> Option<R> flatMap(Function<? super T, ? extends Option<R>> mapper) {
            return mapper.apply(value);
        }

        @Override
        public T orElse(T fallback) {
            return value;
        }
    }

    record None<T>() implements Option<T> {
        @Override
        public <R> Option<R> map(Function<? super T, ? extends R> mapper) {
            return new None<>();
        }

        @Override
        public <R> Option<R> flatMap(Function<? super T, ? extends Option<R>> mapper) {
            return new None<>();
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
        String upper = Option.of("Ada")
                .map(String::toUpperCase)
                .orElse("UNKNOWN");
        System.out.println(upper);
    }
}
```

## Related Patterns

- **Either/Result** handles failures with error information, not merely absence.
- **Monad** is the broader abstraction that `flatMap`-based Option embodies.
- **Functor** is the abstraction behind the `map` operation.
