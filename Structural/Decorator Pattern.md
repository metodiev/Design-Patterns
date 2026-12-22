# Decorator Pattern

## Intent

Attach additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.

## Problem

Suppose you have a `Coffee` class and want to support optional additions such as milk, sugar, and whipped cream. If you use inheritance, you need a separate class for every combination: `CoffeeWithMilk`, `CoffeeWithSugar`, `CoffeeWithMilkAndSugar`, and so on. This causes a class explosion and makes the design rigid.

The Decorator pattern solves this by wrapping an object in another object that implements the same interface. Decorators can be stacked in any combination at runtime.

## When to Use

- When you need to add responsibilities to objects dynamically and transparently.
- When extending behavior through inheritance would create too many subclasses.
- When you need to add and remove responsibilities at runtime.
- When you want to combine behaviors in different orders or combinations.

## When Not to Use

- When the component interface is large and decorators would need to implement many methods just to delegate.
- When object identity matters and wrapping changes the identity seen by the client.
- When a simple subclass or a single optional field would be clearer.

## Pros

1. You can add new responsibilities without changing the original class.
2. You can combine behaviors dynamically at runtime.
3. You can add or remove responsibilities without altering code.
4. It follows the **Single Responsibility Principle**: each decorator handles one concern.
5. It follows the **Open/Closed Principle**: new decorators can be introduced without changing existing code.

## Cons

1. It can be hard to remove a specific wrapper from the middle of a decorator stack.
2. Many small decorator classes can make the design harder to understand.
3. Behavior depends on the order in which decorators are applied.
4. Decorators and their components do not have identical object identity.

## Structure

```mermaid
classDiagram
    class Component {
        <<interface>>
        +operation() void
    }
    class ConcreteComponent {
        +operation() void
    }
    class Decorator {
        <<abstract>>
        -Component component
        +Decorator(Component component)
        +operation() void
    }
    class ConcreteDecoratorA {
        +operation() void
    }
    class ConcreteDecoratorB {
        +operation() void
    }
    Component <|.. ConcreteComponent
    Component <|.. Decorator
    Decorator <|-- ConcreteDecoratorA
    Decorator <|-- ConcreteDecoratorB
    Decorator --> Component : wraps
```

```mermaid
sequenceDiagram
    participant Client
    participant Milk as MilkDecorator
    participant Sugar as SugarDecorator
    participant Coffee as SimpleCoffee
    Client->>Milk: cost()
    Milk->>Sugar: cost()
    Sugar->>Coffee: cost()
    Coffee-->>Sugar: 1.0
    Sugar-->>Milk: 1.5
    Milk-->>Client: 2.0
```

## Design Considerations

1. Define a `Component` interface that both concrete components and decorators implement.
2. Create a base `Decorator` class that holds a reference to a `Component` and delegates operations to it.
3. Create concrete decorators that extend the base decorator and add behavior before or after delegating.
4. Keep decorators stateless when possible.
5. Be careful with decorator ordering when behavior is not commutative.

## Code Example (Java)

### Component

```java
public interface Coffee {
    String getDescription();
    double getCost();
}
```

### Concrete Component

```java
public class SimpleCoffee implements Coffee {
    @Override
    public String getDescription() {
        return "Simple coffee";
    }

    @Override
    public double getCost() {
        return 1.00;
    }
}
```

### Base Decorator

```java
public abstract class CoffeeDecorator implements Coffee {
    protected final Coffee coffee;

    protected CoffeeDecorator(Coffee coffee) {
        this.coffee = coffee;
    }

    @Override
    public String getDescription() {
        return coffee.getDescription();
    }

    @Override
    public double getCost() {
        return coffee.getCost();
    }
}
```

### Concrete Decorators

```java
public class MilkDecorator extends CoffeeDecorator {
    public MilkDecorator(Coffee coffee) {
        super(coffee);
    }

    @Override
    public String getDescription() {
        return coffee.getDescription() + ", milk";
    }

    @Override
    public double getCost() {
        return coffee.getCost() + 0.50;
    }
}

public class SugarDecorator extends CoffeeDecorator {
    public SugarDecorator(Coffee coffee) {
        super(coffee);
    }

    @Override
    public String getDescription() {
        return coffee.getDescription() + ", sugar";
    }

    @Override
    public double getCost() {
        return coffee.getCost() + 0.20;
    }
}

public class WhippedCreamDecorator extends CoffeeDecorator {
    public WhippedCreamDecorator(Coffee coffee) {
        super(coffee);
    }

    @Override
    public String getDescription() {
        return coffee.getDescription() + ", whipped cream";
    }

    @Override
    public double getCost() {
        return coffee.getCost() + 0.70;
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Coffee coffee = new SimpleCoffee();
        coffee = new MilkDecorator(coffee);
        coffee = new SugarDecorator(coffee);
        coffee = new WhippedCreamDecorator(coffee);

        System.out.println(coffee.getDescription());
        System.out.println("Cost: " + coffee.getCost());
    }
}
```

```mermaid
classDiagram
    class Coffee {
        <<interface>>
        +getDescription() String
        +getCost() double
    }
    class SimpleCoffee {
        +getDescription() String
        +getCost() double
    }
    class CoffeeDecorator {
        <<abstract>>
        -Coffee coffee
        +getDescription() String
        +getCost() double
    }
    class MilkDecorator {
        +getDescription() String
        +getCost() double
    }
    class SugarDecorator {
        +getDescription() String
        +getCost() double
    }
    class WhippedCreamDecorator {
        +getDescription() String
        +getCost() double
    }
    Coffee <|.. SimpleCoffee
    Coffee <|.. CoffeeDecorator
    CoffeeDecorator <|-- MilkDecorator
    CoffeeDecorator <|-- SugarDecorator
    CoffeeDecorator <|-- WhippedCreamDecorator
    CoffeeDecorator --> Coffee : wraps
```

```mermaid
flowchart LR
    A["Client"] --> B["WhippedCreamDecorator"]
    B --> C["SugarDecorator"]
    C --> D["MilkDecorator"]
    D --> E["SimpleCoffee"]
```

## Related Patterns

- **Adapter** changes an object's interface; Decorator keeps the interface and adds responsibilities.
- **Composite** represents a tree of components; Decorator wraps a single component to enhance it.
- **Strategy** changes the algorithm used by an object; Decorator changes the object's behavior by wrapping it.
- **Proxy** also wraps an object, but its purpose is to control access rather than add responsibilities.
- **Chain of Responsibility** can be viewed as a dynamic chain, while Decorator builds a static or runtime stack of wrappers.
