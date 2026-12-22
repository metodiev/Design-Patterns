# Abstract Factory Pattern

## Intent

Provide an interface for creating families of related or dependent objects without specifying their concrete classes.

Abstract Factory lets a client create products that belong to the same family and guarantees that those products are compatible with each other.

## Problem

Suppose you are building a cross-platform UI library. You have buttons and checkboxes, and each operating system renders them differently. You do not want the client code to depend on `WinButton`, `MacButton`, `WinCheckbox`, or `MacCheckbox` directly, and you must prevent mixing a Windows button with a macOS checkbox.

Abstract Factory solves this by introducing a factory interface that creates a complete family of products. A concrete factory (`WinFactory` or `MacFactory`) creates only products from its own family.

## When to Use

- When your system needs to work with multiple families of related products.
- When you need to enforce that products from the same family are used together.
- When you want to hide the concrete product classes from client code.
- When the system is configured with one product family at a time.

## When Not to Use

- When you only create one kind of product — use **Factory Method** instead.
- When the product families rarely change and adding new factories would add unnecessary complexity.
- When the number of product types grows constantly, because every new product requires a new method in every factory.

## Pros

1. You can be sure that products created by one factory are compatible with each other.
2. You avoid tight coupling between concrete product classes and client code.
3. **Single Responsibility Principle:** product creation code is centralized in one place.
4. **Open/Closed Principle:** you can introduce a new product family without changing existing client code.

## Cons

1. Adding a new kind of product requires extending the factory interface and all concrete factories, which can break the Open/Closed Principle.
2. The pattern increases the number of classes and interfaces.

## Structure

```mermaid
classDiagram
    class AbstractFactory {
        <<interface>>
        +createProductA() AbstractProductA
        +createProductB() AbstractProductB
    }
    class ConcreteFactory1 {
        +createProductA() AbstractProductA
        +createProductB() AbstractProductB
    }
    class ConcreteFactory2 {
        +createProductA() AbstractProductA
        +createProductB() AbstractProductB
    }
    class AbstractProductA {
        <<interface>>
        +operationA() void
    }
    class AbstractProductB {
        <<interface>>
        +operationB() void
    }
    class ProductA1 {
        +operationA() void
    }
    class ProductA2 {
        +operationA() void
    }
    class ProductB1 {
        +operationB() void
    }
    class ProductB2 {
        +operationB() void
    }
    AbstractFactory <|.. ConcreteFactory1
    AbstractFactory <|.. ConcreteFactory2
    AbstractProductA <|.. ProductA1
    AbstractProductA <|.. ProductA2
    AbstractProductB <|.. ProductB1
    AbstractProductB <|.. ProductB2
    ConcreteFactory1 ..> ProductA1 : creates
    ConcreteFactory1 ..> ProductB1 : creates
    ConcreteFactory2 ..> ProductA2 : creates
    ConcreteFactory2 ..> ProductB2 : creates
```

```mermaid
sequenceDiagram
    participant Client
    participant Factory as GUIFactory
    participant Button as Button
    participant Checkbox as Checkbox
    Client->>Factory: createButton()
    Factory-->>Client: WinButton
    Client->>Factory: createCheckbox()
    Factory-->>Client: WinCheckbox
    Client->>Button: paint()
    Client->>Checkbox: paint()
```

## Design Considerations

1. Identify the product families and the individual product types in each family.
2. Declare an abstract factory interface with one creation method per product type.
3. Implement concrete factories for each product family.
4. Keep product interfaces narrow so that clients depend only on the operations they need.
5. Choose the concrete factory once, usually based on configuration or the runtime environment, and pass it to the client.
6. Consider using a factory registry or dependency injection to select the factory.

## Code Example (Java)

### Product Interfaces

```java
public interface Button {
    void paint();
}

public interface Checkbox {
    void paint();
}
```

### Concrete Products

```java
public class WinButton implements Button {
    @Override
    public void paint() {
        System.out.println("Rendering a Windows button");
    }
}

public class WinCheckbox implements Checkbox {
    @Override
    public void paint() {
        System.out.println("Rendering a Windows checkbox");
    }
}

public class MacButton implements Button {
    @Override
    public void paint() {
        System.out.println("Rendering a macOS button");
    }
}

public class MacCheckbox implements Checkbox {
    @Override
    public void paint() {
        System.out.println("Rendering a macOS checkbox");
    }
}
```

### Abstract Factory and Concrete Factories

```java
public interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

public class WinFactory implements GUIFactory {
    @Override
    public Button createButton() {
        return new WinButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new WinCheckbox();
    }
}

public class MacFactory implements GUIFactory {
    @Override
    public Button createButton() {
        return new MacButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new MacCheckbox();
    }
}
```

### Client

```java
public class Application {
    private final GUIFactory factory;

    public Application(GUIFactory factory) {
        this.factory = factory;
    }

    public void renderUI() {
        Button button = factory.createButton();
        Checkbox checkbox = factory.createCheckbox();

        button.paint();
        checkbox.paint();
    }
}

public class Main {
    public static void main(String[] args) {
        GUIFactory factory = new WinFactory();
        new Application(factory).renderUI();
    }
}
```

```mermaid
classDiagram
    class GUIFactory {
        <<interface>>
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class WinFactory {
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class MacFactory {
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class Button {
        <<interface>>
        +paint() void
    }
    class Checkbox {
        <<interface>>
        +paint() void
    }
    class WinButton {
        +paint() void
    }
    class WinCheckbox {
        +paint() void
    }
    class MacButton {
        +paint() void
    }
    class MacCheckbox {
        +paint() void
    }
    class Application {
        -GUIFactory factory
        +renderUI() void
    }
    GUIFactory <|.. WinFactory
    GUIFactory <|.. MacFactory
    Button <|.. WinButton
    Button <|.. MacButton
    Checkbox <|.. WinCheckbox
    Checkbox <|.. MacCheckbox
    WinFactory ..> WinButton : creates
    WinFactory ..> WinCheckbox : creates
    MacFactory ..> MacButton : creates
    MacFactory ..> MacCheckbox : creates
    Application --> GUIFactory : uses
```

## Related Patterns

- **Factory Method** creates one product; Abstract Factory creates families of products and is often implemented with Factory Methods.
- **Builder** focuses on constructing a complex object step by step, while Abstract Factory focuses on creating a family of related objects.
- **Singleton** is often used to implement a concrete factory when only one factory instance is needed.
- **Facade** provides a simplified interface to a subsystem, while Abstract Factory provides an interface for creating families of products.
