# Simple Factory Pattern

> This pattern is not one of the original Gang of Four (GoF) 23 patterns. It is a common lightweight alternative to the Factory Method pattern.

## Intent

Centralize object creation in one class or method and return products through a common interface.

## Problem

Client code often needs to create different implementations of an interface based on some input, such as a configuration value or a user choice. If the creation logic is spread across the application, every client must know all concrete classes and every change to the product set requires changes in many places.

## When to Use

- When object creation is simple and centralized in one place.
- When clients should not know about concrete product classes.
- When the set of products is small and changes infrequently.
- When you want to avoid spreading `if`/`switch` creation logic across the codebase.

## When Not to Use

- When the product set changes frequently; every new product requires modifying the factory (violates the Open/Closed Principle).
- When subclasses should decide which product to create; use **Factory Method** instead.
- When you need families of related products; use **Abstract Factory** instead.

## Pros

1. Centralizes creation logic and removes duplication.
2. Decouples clients from concrete implementations.
3. Simple to implement and easy to understand.
4. Follows the Single Responsibility Principle by moving creation out of client classes.

## Cons

1. Adding a new product requires modifying the factory, violating the Open/Closed Principle.
2. The factory class can grow into a large conditional statement.
3. The factory becomes a dependency for every client that creates products.

## Structure

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +draw() void
    }
    class Circle {
        +draw() void
    }
    class Rectangle {
        +draw() void
    }
    class ShapeFactory {
        +createShape(ShapeType type) Shape
    }
    class Client
    Shape <|.. Circle
    Shape <|.. Rectangle
    ShapeFactory ..> Shape : creates
    ShapeFactory ..> Circle : creates
    ShapeFactory ..> Rectangle : creates
    Client ..> ShapeFactory : uses
```

```mermaid
sequenceDiagram
    participant Client
    participant Factory as ShapeFactory
    participant Circle
    participant Rectangle
    Client->>Factory: createShape(ShapeType.CIRCLE)
    alt type is CIRCLE
        Factory->>Circle: new Circle()
        Factory-->>Client: Shape
    else type is RECTANGLE
        Factory->>Rectangle: new Rectangle()
        Factory-->>Client: Shape
    end
    Client->>Circle: draw()
```

## Code Example (Java)

### Product and Concrete Products

```java
public interface Shape {
    void draw();
}

public class Circle implements Shape {
    @Override
    public void draw() {
        System.out.println("Drawing a circle");
    }
}

public class Rectangle implements Shape {
    @Override
    public void draw() {
        System.out.println("Drawing a rectangle");
    }
}
```

### Simple Factory

```java
public enum ShapeType {
    CIRCLE,
    RECTANGLE
}

public final class ShapeFactory {
    private ShapeFactory() {
    }

    public static Shape createShape(ShapeType type) {
        if (type == null) {
            throw new IllegalArgumentException("Shape type is required");
        }
        switch (type) {
            case CIRCLE:
                return new Circle();
            case RECTANGLE:
                return new Rectangle();
            default:
                throw new IllegalArgumentException("Unknown shape type: " + type);
        }
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Shape shape = ShapeFactory.createShape(ShapeType.CIRCLE);
        shape.draw();
    }
}
```

## Related Patterns

- **Factory Method** lets subclasses decide which product to instantiate and follows the Open/Closed Principle more strictly.
- **Abstract Factory** creates families of related products.
- **Dependency Injection** can provide the factory or the created product from outside the client.
