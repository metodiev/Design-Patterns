# Visitor Pattern

## Intent

Represent an operation to be performed on the elements of an object structure. Visitor lets you define a new operation without changing the classes of the elements on which it operates.

## Problem

Suppose you have a set of shape classes: `Circle`, `Rectangle`, and `Triangle`. You need to perform several unrelated operations on them, such as calculating area, exporting to XML, or drawing them. Adding a method for every operation to every shape class bloats the classes and mixes different concerns.

The Visitor pattern moves these operations into separate visitor classes. Each shape accepts a visitor and calls the appropriate visitor method for itself. This mechanism is called **double dispatch**: the operation executed depends on both the element type and the visitor type.

## When to Use

- When you need to perform many unrelated operations on an object structure.
- When these operations are not part of the core responsibility of the element classes.
- When the element class hierarchy is stable and rarely changes.
- When you want to keep related operations together in one visitor class.

## When Not to Use

- When the element hierarchy changes frequently; every new element type requires updating the visitor interface.
- When the visitor needs access to private state that the element does not expose.
- When the object structure is small and simple, and adding visitor classes would be overkill.

## Pros

1. It follows the **Open/Closed Principle** for operations: new visitors can be added without changing element classes.
2. It follows the **Single Responsibility Principle**: each visitor implements one focused operation.
3. It gathers related operations into a single class.
4. It keeps element classes clean and focused on their core responsibilities.

## Cons

1. Adding a new element type requires updating every visitor.
2. The visitor interface may need access to element internals, which can weaken encapsulation.
3. The double-dispatch mechanism can be harder for newcomers to understand.
4. It is less useful when the set of element types changes often.

## Structure

```mermaid
classDiagram
    class Visitor {
        <<interface>>
        +visitCircle(Circle circle) void
        +visitRectangle(Rectangle rectangle) void
    }
    class Element {
        <<interface>>
        +accept(Visitor visitor) void
    }
    class Circle {
        -double radius
        +accept(Visitor visitor) void
    }
    class Rectangle {
        -double width
        -double height
        +accept(Visitor visitor) void
    }
    class AreaVisitor {
        +visitCircle(Circle circle) void
        +visitRectangle(Rectangle rectangle) void
    }
    class ObjectStructure {
        -List elements
        +add(Element element) void
        +accept(Visitor visitor) void
    }
    Visitor <|.. AreaVisitor
    Element <|.. Circle
    Element <|.. Rectangle
    ObjectStructure --> Element : contains
```

```mermaid
sequenceDiagram
    participant Client
    participant Drawing as ObjectStructure
    participant Circle
    participant Visitor as AreaVisitor
    Client->>Drawing: accept(areaVisitor)
    Drawing->>Circle: accept(areaVisitor)
    Circle->>Visitor: visitCircle(this)
    Visitor-->>Circle: circle processed
    Drawing->>Circle: next element
    Visitor-->>Client: operation complete
```

## Double Dispatch

In Java, calling `visitor.visit(this)` inside `Circle.accept()` selects the `visit(Circle)` overload at compile time. The request goes through two dispatches:

1. `shape.accept(visitor)` dispatches on the element's runtime type.
2. `visitor.visit(this)` dispatches on the visitor's runtime type and the element's static type.

This lets a visitor know both the element and the visitor type without `instanceof` checks.

## Design Considerations

1. Define a visitor interface with one `visit` method for each element type.
2. Define an element interface with an `accept(Visitor)` method.
3. Implement each element so that `accept` calls the matching visitor method.
4. Use an object structure (for example, a composite `Drawing`) to traverse elements.
5. Keep the element hierarchy stable, because adding a new element requires updating all visitors.
6. Consider returning a value from visitor methods instead of printing, to make the operation reusable.

## Code Example (Java)

### Visitor Interface

```java
public interface ShapeVisitor {
    void visit(Circle circle);
    void visit(Rectangle rectangle);
}
```

### Element Interface and Concrete Elements

```java
public interface Shape {
    void accept(ShapeVisitor visitor);
}

public class Circle implements Shape {
    private final double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    public double getRadius() {
        return radius;
    }

    @Override
    public void accept(ShapeVisitor visitor) {
        visitor.visit(this);
    }
}

public class Rectangle implements Shape {
    private final double width;
    private final double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    public double getWidth() {
        return width;
    }

    public double getHeight() {
        return height;
    }

    @Override
    public void accept(ShapeVisitor visitor) {
        visitor.visit(this);
    }
}
```

### Concrete Visitors

```java
public class AreaVisitor implements ShapeVisitor {
    @Override
    public void visit(Circle circle) {
        double area = Math.PI * circle.getRadius() * circle.getRadius();
        System.out.println("Circle area: " + area);
    }

    @Override
    public void visit(Rectangle rectangle) {
        double area = rectangle.getWidth() * rectangle.getHeight();
        System.out.println("Rectangle area: " + area);
    }
}

public class PerimeterVisitor implements ShapeVisitor {
    @Override
    public void visit(Circle circle) {
        double perimeter = 2 * Math.PI * circle.getRadius();
        System.out.println("Circle perimeter: " + perimeter);
    }

    @Override
    public void visit(Rectangle rectangle) {
        double perimeter = 2 * (rectangle.getWidth() + rectangle.getHeight());
        System.out.println("Rectangle perimeter: " + perimeter);
    }
}
```

### Object Structure and Usage

```java
import java.util.ArrayList;
import java.util.List;

public class Drawing {
    private final List<Shape> shapes = new ArrayList<>();

    public void add(Shape shape) {
        shapes.add(shape);
    }

    public void accept(ShapeVisitor visitor) {
        for (Shape shape : shapes) {
            shape.accept(visitor);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Drawing drawing = new Drawing();
        drawing.add(new Circle(5));
        drawing.add(new Rectangle(4, 6));

        drawing.accept(new AreaVisitor());
        drawing.accept(new PerimeterVisitor());
    }
}
```

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +accept(ShapeVisitor visitor) void
    }
    class Circle {
        -double radius
        +getRadius() double
        +accept(ShapeVisitor visitor) void
    }
    class Rectangle {
        -double width
        -double height
        +getWidth() double
        +getHeight() double
        +accept(ShapeVisitor visitor) void
    }
    class ShapeVisitor {
        <<interface>>
        +visit(Circle circle) void
        +visit(Rectangle rectangle) void
    }
    class AreaVisitor {
        +visit(Circle circle) void
        +visit(Rectangle rectangle) void
    }
    class PerimeterVisitor {
        +visit(Circle circle) void
        +visit(Rectangle rectangle) void
    }
    class Drawing {
        -List shapes
        +add(Shape shape) void
        +accept(ShapeVisitor visitor) void
    }
    Shape <|.. Circle
    Shape <|.. Rectangle
    ShapeVisitor <|.. AreaVisitor
    ShapeVisitor <|.. PerimeterVisitor
    Circle ..> ShapeVisitor : calls visit
    Rectangle ..> ShapeVisitor : calls visit
    Drawing --> Shape : contains
```

## Related Patterns

- **Composite** is often used as the object structure that visitors traverse.
- **Iterator** can traverse elements, while Visitor applies an operation to each element.
- **Interpreter** can use Visitor to add operations to an expression tree.
- **Strategy** selects one algorithm; Visitor defines an operation over an entire object structure.
- The pattern is a classic trade-off between adding new operations and adding new element types.
