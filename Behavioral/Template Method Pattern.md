# Template Method Pattern

## Intent

Define the skeleton of an algorithm in an operation, deferring some steps to subclasses. Template Method lets subclasses redefine certain steps of an algorithm without changing the algorithm's structure.

## Problem

Many algorithms share the same overall sequence of steps, but differ in a few details. For example, preparing tea and coffee follows the same process — boil water, brew, pour into a cup, add condiments — yet the brewing and condiment steps differ.

If each algorithm is implemented separately, the common sequence is duplicated. If the whole algorithm is placed in a base class and subclasses override everything, the structure of the algorithm is no longer enforced.

The Template Method pattern keeps the algorithm skeleton in a base class and allows subclasses to customize specific steps.

## When to Use

- When you have an algorithm with a fixed sequence of steps and some steps can vary.
- When you want to avoid duplicating the common parts of similar algorithms.
- When you want to control which steps subclasses can override and which must remain fixed.
- When you want to provide extension points (hooks) for subclasses.

## When Not to Use

- When the algorithm has no common structure or every step varies independently.
- When composition (for example, **Strategy**) would be more flexible than inheritance.
- When the algorithm evolves in many directions and a rigid template would become a burden.

## Pros

1. You can let clients override only certain parts of a large algorithm, reducing the impact of changes.
2. You avoid code duplication by moving the common algorithm into a base class.
3. It follows the **Open/Closed Principle**: new behavior can be added through subclasses.
4. It enforces a consistent algorithm structure.

## Cons

1. Some clients might be limited by the skeleton of the algorithm.
2. The pattern uses inheritance, which can lead to deep class hierarchies.
3. It can violate the **Liskov Substitution Principle** if subclasses do not honor the base class contract.
4. There may be many small methods, which can make the design harder to read.

## Structure

```mermaid
classDiagram
    class AbstractClass {
        <<abstract>>
        +templateMethod() void
        #primitiveOperation1() void
        #primitiveOperation2() void
        #hook() void
    }
    class ConcreteClassA {
        #primitiveOperation1() void
        #primitiveOperation2() void
    }
    class ConcreteClassB {
        #primitiveOperation1() void
        #primitiveOperation2() void
    }
    AbstractClass <|-- ConcreteClassA
    AbstractClass <|-- ConcreteClassB
```

`templateMethod()` is usually `final` so that subclasses cannot change the algorithm's structure.

```mermaid
sequenceDiagram
    participant Client
    participant Beverage as Beverage
    participant Steps as Subclass steps
    Client->>Beverage: prepare()
    Beverage->>Beverage: boilWater()
    Beverage->>Steps: brew()
    Steps-->>Beverage: brewed
    Beverage->>Beverage: pourInCup()
    Beverage->>Steps: addCondiments()
    Steps-->>Beverage: condiments added
    Beverage-->>Client: beverage ready
```

## Design Considerations

1. Identify the algorithm's fixed sequence and the steps that vary.
2. Put the fixed sequence in a `final` template method in the base class.
3. Declare abstract methods for mandatory steps that subclasses must implement.
4. Provide hook methods with default implementations for optional steps.
5. Keep the base class focused on the algorithm; avoid putting unrelated logic in it.
6. Prefer Strategy when you need to swap the entire algorithm at runtime rather than customize individual steps.

## Code Example (Java)

### Abstract Class

```java
public abstract class Beverage {
    public final void prepare() {
        boilWater();
        brew();
        pourInCup();
        if (customerWantsCondiments()) {
            addCondiments();
        }
    }

    private void boilWater() {
        System.out.println("Boiling water");
    }

    private void pourInCup() {
        System.out.println("Pouring into cup");
    }

    protected abstract void brew();

    protected abstract void addCondiments();

    // Hook: subclasses may override this to skip or customize the step.
    protected boolean customerWantsCondiments() {
        return true;
    }
}
```

### Concrete Classes

```java
public class Tea extends Beverage {
    @Override
    protected void brew() {
        System.out.println("Steeping the tea");
    }

    @Override
    protected void addCondiments() {
        System.out.println("Adding lemon");
    }
}

public class Coffee extends Beverage {
    @Override
    protected void brew() {
        System.out.println("Dripping coffee through filter");
    }

    @Override
    protected void addCondiments() {
        System.out.println("Adding sugar and milk");
    }

    @Override
    protected boolean customerWantsCondiments() {
        return true;
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Beverage tea = new Tea();
        tea.prepare();

        System.out.println();

        Beverage coffee = new Coffee();
        coffee.prepare();
    }
}
```

```mermaid
flowchart TD
    A["prepare()"] --> B["boilWater()"]
    B --> C["brew()"]
    C --> D["pourInCup()"]
    D --> E{"customerWantsCondiments()?"}
    E -->|Yes| F["addCondiments()"]
    E -->|No| G["Done"]
    F --> G
```

```mermaid
classDiagram
    class Beverage {
        <<abstract>>
        +prepare() void
        -boilWater() void
        -pourInCup() void
        #brew() void
        #addCondiments() void
        #customerWantsCondiments() boolean
    }
    class Tea {
        #brew() void
        #addCondiments() void
    }
    class Coffee {
        #brew() void
        #addCondiments() void
        #customerWantsCondiments() boolean
    }
    Beverage <|-- Tea
    Beverage <|-- Coffee
```

## Related Patterns

- **Factory Method** is a specialization of Template Method where one of the steps creates an object.
- **Strategy** lets you swap the entire algorithm at runtime, while Template Method uses inheritance to vary individual steps.
- **Builder** also constructs objects step by step, but Builder uses composition and a builder object rather than a fixed template method.
- **Hook methods** are an important extension mechanism in frameworks.
