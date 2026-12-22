
# Builder Pattern

## Intent

Construct complex objects step by step. The Builder pattern lets you produce different types and representations of an object using the same construction code.

It hides the process of building complex objects. A builder is an object able to construct other objects. It constructs and assembles different object parts to build the result objects.
The builder pattern is not just about encapsulation and hiding of the creation process; it is also designed for reusability and flexibility.

## Structure

```mermaid
classDiagram
    class Director {
        -Builder builder
        +construct() void
    }
    class Builder {
        <<interface>>
        +reset() void
        +buildPartA() void
        +buildPartB() void
        +getResult() Product
    }
    class ConcreteBuilder {
        -Product product
        +reset() void
        +buildPartA() void
        +buildPartB() void
        +getResult() Product
    }
    class Product
    Director --> Builder : uses
    Builder <|.. ConcreteBuilder
    ConcreteBuilder --> Product : builds
    ConcreteBuilder ..> Product : creates
```

```mermaid
sequenceDiagram
    participant Client
    participant Director
    participant Builder as PizzaBuilder
    participant Pizza
    Client->>Builder: new PizzaBuilder()
    Client->>Director: constructNeapolitanPizza(builder)
    Director->>Builder: name("Neapolitan Pizza")
    Director->>Builder: size("Medium")
    Director->>Builder: crust("Thin")
    Director->>Builder: topping("Tomatoes")
    Builder-->>Director: this
    Director->>Builder: build()
    Builder->>Pizza: new Pizza(this)
    Builder-->>Director: Pizza
    Director-->>Client: Pizza
```

## When to use the builder pattern

1. When you have a complex class with many constructor parameters.
2. When you have to build complex composite tree objects.
3. When you want to build different representations of your complex objects, but still use the same general steps.
4. When you want to validate an object before it is created.

## Pros

1. Provides clear separation between the construction and representation of an object.
2. Provides finer control over the steps of the construction process.
3. It supports changing the internal representation of objects.
4. It avoids telescoping constructors and makes client code more readable.

## Cons

1. A distinct Concrete Builder must be created for each type of object.
2. Builder classes must be mutable.
3. May hamper or complicate dependency injection.

## Design Considerations

1. Encapsulate creating and assembling the parts of a complex object in a separate Builder object.
2. Create a specific class (a Director) which delegates object creation to a Builder object instead of creating the objects directly.
3. Look for synergy in the family of objects you are modelling. You should be able to use the same construction process by delegating to different Builder objects to create different representations of a complex object.


## Code

```java
import java.util.ArrayList;
import java.util.List;

public class Pizza {

    private final String name;
    private final String size;
    private final String crust;
    private final List<String> toppings;

    // Constructor
    private Pizza(PizzaBuilder builder) {
        this.name = builder.name;
        this.size = builder.size;
        this.crust = builder.crust;
        this.toppings = new ArrayList<>(builder.toppings);
    }

    // Getter methods to access the properties of Pizza
    public String getName() {
        return name;
    }

    public String getSize() {
        return size;
    }

    public String getCrust() {
        return crust;
    }

    public List<String> getToppings() {
        return new ArrayList<>(toppings);
    }

    public static class PizzaBuilder {

        private String name;
        private String size;
        private String crust;
        private final List<String> toppings = new ArrayList<>();

        // Builder methods for setting properties
        public PizzaBuilder name(String name) {
            this.name = name;
            return this;
        }

        public PizzaBuilder size(String size) {
            this.size = size;
            return this;
        }

        public PizzaBuilder crust(String crust) {
            this.crust = crust;
            return this;
        }

        public PizzaBuilder topping(String topping) {
            this.toppings.add(topping);
            return this;
        }

        // Builds the new Pizza object using the attributes set in the builder.
        public Pizza build() {
            return new Pizza(this);
        }
    }
}
```


Now let's create our PizzaDirector:

```java
public class PizzaDirector {
    public static Pizza constructNeapolitanPizza(Pizza.PizzaBuilder builder) {
        return builder.name("Neapolitan Pizza")
                .size("Medium")
                .crust("Thin")
                .topping("Tomatoes")
                .topping("Mozzarella Cheese")
                .topping("Basil")
                .build();
    }
}
```

```mermaid
classDiagram
    class PizzaDirector {
        +constructNeapolitanPizza(PizzaBuilder builder) Pizza
    }
    class Pizza {
        -String name
        -String size
        -String crust
        -List toppings
        -Pizza(PizzaBuilder builder)
        +getName() String
        +getSize() String
        +getCrust() String
        +getToppings() List
    }
    class PizzaBuilder {
        -String name
        -String size
        -String crust
        -List toppings
        +name(String name) PizzaBuilder
        +size(String size) PizzaBuilder
        +crust(String crust) PizzaBuilder
        +topping(String topping) PizzaBuilder
        +build() Pizza
    }
    PizzaDirector ..> PizzaBuilder : configures
    PizzaBuilder ..> Pizza : creates
    Pizza *-- PizzaBuilder : nested builder
```

## Builder with Validation

```mermaid
classDiagram
    class User {
        -String name
        -int age
        -String email
        -User(Builder builder)
    }
    class Builder {
        -String name
        -int age
        -String email
        +Builder(String name)
        +age(int age) Builder
        +email(String email) Builder
        +build() User
        -validate() void
    }
    User ..> Builder : created from
```

```mermaid
sequenceDiagram
    participant Client
    participant Builder as User.Builder
    participant User
    Client->>Builder: new Builder("Alice")
    Client->>Builder: age(30)
    Client->>Builder: email("alice@example.com")
    Client->>Builder: build()
    Builder->>Builder: validate()
    alt invalid data
        Builder-->>Client: throw IllegalStateException
    else valid data
        Builder->>User: new User(this)
        Builder-->>Client: User
    end
```

```java
public class User {
    private final String name;
    private final int age;
    private final String email;

    private User(Builder builder) {
        this.name = builder.name;
        this.age = builder.age;
        this.email = builder.email;
    }

    public static class Builder {
        private final String name;
        private int age;
        private String email;

        public Builder(String name) {
            this.name = name;
        }

        public Builder age(int age) {
            this.age = age;
            return this;
        }

        public Builder email(String email) {
            this.email = email;
            return this;
        }

        public User build() {
            validate();
            return new User(this);
        }

        private void validate() {
            if (name == null || name.isBlank()) {
                throw new IllegalStateException("Name is required");
            }
            if (age < 0 || age > 120) {
                throw new IllegalStateException("Invalid age");
            }
            if (email != null && !email.contains("@")) {
                throw new IllegalStateException("Invalid email");
            }
        }
    }
}
```

## Builder + Immutability

```mermaid
classDiagram
    class Order {
        -String id
        -List items
        -Order(Builder builder)
        +getItems() List
    }
    class Builder {
        -String id
        -List items
        +Builder(String id)
        +items(List items) Builder
        +build() Order
    }
    Order ..> Builder : created from
    note for Order "All fields are final; collections are defensively copied"
```

```java
import java.util.List;

public final class Order {
    private final String id;
    private final List<String> items;

    private Order(Builder builder) {
        this.id = builder.id;
        this.items = List.copyOf(builder.items); // defensive copy
    }

    public List<String> getItems() {
        return items; // already unmodifiable
    }

    public static class Builder {
        private final String id;
        private List<String> items;

        public Builder(String id) {
            this.id = id;
        }

        public Builder items(List<String> items) {
            this.items = List.copyOf(items); // defensive copy
            return this;
        }

        public Order build() {
            if (items == null || items.isEmpty()) {
                throw new IllegalStateException("Items cannot be empty");
            }
            return new Order(this);
        }
    }
}
```
