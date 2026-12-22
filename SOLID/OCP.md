# Open/Closed Principle (OCP)

Software entities should be open for extension but closed for modification.

You should be able to add new behavior without modifying existing, working code.

## Violation

`AreaCalculator` must be modified every time a new shape is added. It also needs `instanceof` checks and type casts.

```mermaid
classDiagram
    class AreaCalculator {
        +calculateArea(Object shape) double
    }
    class Rectangle {
        -double width
        -double height
    }
    class Circle {
        -double radius
    }
    AreaCalculator ..> Rectangle : instanceof and cast
    AreaCalculator ..> Circle : instanceof and cast
    note for AreaCalculator "Must be modified for every new shape"
```

```java
public class AreaCalculator {
    public double calculateArea(Object shape) {
        if (shape instanceof Rectangle) {
            Rectangle rectangle = (Rectangle) shape;
            return rectangle.getWidth() * rectangle.getHeight();
        } else if (shape instanceof Circle) {
            Circle circle = (Circle) shape;
            return Math.PI * circle.getRadius() * circle.getRadius();
        }
        return 0;
    }
}
```

## Refactored Design

Introduce a `Shape` abstraction. Each shape implements its own `area()` method, and `AreaCalculator` works only with `Shape`.

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +area() double
    }
    class Rectangle {
        -double width
        -double height
        +area() double
    }
    class Circle {
        -double radius
        +area() double
    }
    class AreaCalculator {
        +calcShapeArea(Shape shape) double
        +calcTotalArea(List shapes) double
    }
    Shape <|.. Rectangle
    Shape <|.. Circle
    AreaCalculator --> Shape : depends on abstraction
```

```java
public interface Shape {
    double area();
}

public class Rectangle implements Shape {
    private final double width;
    private final double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    @Override
    public double area() {
        return width * height;
    }
}

public class Circle implements Shape {
    private final double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    @Override
    public double area() {
        return Math.PI * radius * radius;
    }
}
```

The refactored `AreaCalculator` looks like this:

```java
import java.util.List;

public class AreaCalculator {
    public double calcShapeArea(Shape shape) {
        return shape.area();
    }

    public double calcTotalArea(List<Shape> shapes) {
        double totalArea = 0;
        for (Shape shape : shapes) {
            totalArea += shape.area();
        }
        return totalArea;
    }
}
```

Adding a new shape, such as a `Triangle`, does not require changing `AreaCalculator`:

```mermaid
flowchart LR
    A["Add a new shape"] --> B["Create a class implementing Shape"]
    B --> C["Implement area()"]
    C --> D["AreaCalculator works without modification"]
```

## Benefits

- Existing code is closed for modification.
- New shapes are added by creating new classes.
- Polymorphism replaces conditional type checks.
- The design is easier to test and extend.

