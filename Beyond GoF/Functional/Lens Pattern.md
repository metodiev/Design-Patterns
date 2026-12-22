# Lens Pattern

> This pattern is a functional programming pattern and is not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Provide a composable getter and setter pair that focuses on part of an immutable structure, enabling readable nested reads and updates without mutation.

## Problem

Updating deeply nested immutable data requires copying every ancestor manually. The code is verbose and easy to get wrong, especially when several fields must be preserved. Plain getters and setters are not composable, and exposing them can weaken encapsulation.

A lens bundles a focused getter with a functional setter that returns a new structure, and lenses can be composed to reach deeper parts.

## When to Use

- When models are immutable and nested.
- When repeated copy-and-update code appears across the codebase.
- When you want reusable, composable accessors for fields.
- When updating state in functional reducers or domain models.

## When Not to Use

- When objects are simple and flat.
- When local mutation is safe and performance-sensitive.
- When the data model is not under your control and lenses add unnecessary ceremony.
- When a mapping or serialization framework already handles updates declaratively.

## Pros

1. Makes immutable updates concise and safe.
2. Lenses compose to address deeply nested fields.
3. Reusable across the application.
4. Keeps update logic next to the model definition.
5. Eliminates repetitive manual copying.

## Cons

1. Adds an abstraction and generics to simple code.
2. Defining lenses involves boilerplate.
3. Java syntax makes functional lenses verbose.
4. Overuse can undermine encapsulation by exposing internals.

## Structure

```mermaid
classDiagram
    class Lens {
        -Function getter
        -BiFunction setter
        +get(Object source) Object
        +set(Object source, Object value) Object
        +compose(Lens inner) Lens
    }
    class Person {
        -String name
        -Address address
    }
    class Address {
        -String city
    }
    class Client
    Client ..> Lens : uses
    Lens ..> Person : focuses on
    Lens ..> Address : composes
```

```mermaid
sequenceDiagram
    participant Client
    participant CityLens as personCity
    participant AddressLens as addressLens
    participant Person as Person
    Client->>CityLens: set(person, "Berlin")
    CityLens->>Person: get current address
    Person-->>CityLens: Address("London")
    CityLens->>AddressLens: set(address, "Berlin")
    AddressLens-->>CityLens: Address("Berlin")
    CityLens-->>Client: updated Person with Berlin address
```

## Code Example (Java)

### Lens

```java
import java.util.function.BiFunction;
import java.util.function.Function;

public final class Lens<S, A> {
    private final Function<S, A> getter;
    private final BiFunction<S, A, S> setter;

    public Lens(Function<S, A> getter, BiFunction<S, A, S> setter) {
        this.getter = getter;
        this.setter = setter;
    }

    public A get(S source) {
        return getter.apply(source);
    }

    public S set(S source, A value) {
        return setter.apply(source, value);
    }

    public <B> Lens<S, B> compose(Lens<A, B> inner) {
        return new Lens<>(
                source -> inner.get(getter.apply(source)),
                (source, value) -> setter.apply(source, inner.set(getter.apply(source), value))
        );
    }
}
```

### Usage

```java
public record Address(String city) {}

public record Person(String name, Address address) {}

public class Main {
    public static void main(String[] args) {
        Lens<Person, Address> addressLens =
                new Lens<>(Person::address, (p, a) -> new Person(p.name(), a));
        Lens<Address, String> cityLens =
                new Lens<>(Address::city, (a, c) -> new Address(c));

        Lens<Person, String> personCity = addressLens.compose(cityLens);

        Person person = new Person("Ada", new Address("London"));
        Person moved = personCity.set(person, "Berlin");

        System.out.println(personCity.get(moved));
    }
}
```

## Related Patterns

- **Functor** maps values inside a container without modifying structure.
- **Monad** chains computations over wrapped values.
- **Builder** also constructs modified objects, but focuses on whole-object assembly.
- **Pipeline** composes transformations.
