# Prototype Pattern

## Intent

Specify the kinds of objects to create using a prototypical instance, and create new objects by copying this prototype.

## Problem

Creating an object from scratch can be expensive or complicated, especially when the object must be initialized with many fields, fetched from a database, or configured through a long setup process. Sometimes you also need to create many objects that differ only slightly from an existing one.

Instead of rebuilding the object, the Prototype pattern lets you clone an existing object that serves as a prototype.

## When to Use

- When object creation is expensive, slow, or requires complex initialization.
- When you need many objects that are similar to an existing object with only small differences.
- When you want to avoid creating a hierarchy of factory classes that mirrors a hierarchy of product classes.
- When an object's state must be copied without exposing its internal details.

## When Not to Use

- When objects are simple and cheap to construct directly.
- When objects contain complex graphs of references that are hard to copy correctly.
- When sharing mutable state between copies would be dangerous.

## Pros

1. You can clone objects without coupling client code to their concrete classes.
2. You can avoid repeated initialization code.
3. You can produce complex objects more conveniently.
4. It follows the **Open/Closed Principle** because new prototypes can be introduced without changing client code.

## Cons

1. Cloning complex objects with circular references or deeply nested mutable state can be difficult.
2. Deep copy logic must be implemented carefully per class.
3. Classes with private fields may require extra work to support copying.

## Structure

```mermaid
classDiagram
    class Prototype {
        <<interface>>
        +clone() Prototype
    }
    class ConcretePrototype1 {
        -String field
        +clone() Prototype
    }
    class ConcretePrototype2 {
        -int field
        +clone() Prototype
    }
    class Client {
        -Prototype prototype
        +operation() void
    }
    Prototype <|.. ConcretePrototype1
    Prototype <|.. ConcretePrototype2
    Client --> Prototype : clones
```

```mermaid
sequenceDiagram
    participant Client
    participant Prototype as Circle prototype
    participant Clone as Circle clone
    Client->>Prototype: clone()
    Prototype->>Clone: new Circle(this)
    Prototype-->>Client: cloned Circle
    Client->>Clone: draw()
```

## Shallow Copy vs Deep Copy

A **shallow copy** copies primitive fields and object references. If the object contains a mutable list, both copies share that list.

A **deep copy** copies the object and recursively copies all referenced mutable objects.

```mermaid
flowchart LR
    A["Original Shape"] --> B["color, x, y"]
    A --> C["List of points"]
    D["Shallow Copy"] --> E["same List reference as original"]
    F["Deep Copy"] --> G["new List with copied points"]
    A -.-> E
    A -.-> G
```

In Java, a copy constructor is often safer and clearer than `Object.clone()`:

```java
public Circle(Circle source) {
    super(source);
    this.radius = source.radius;
    this.points = new ArrayList<>(source.points); // deep copy of the list
}
```

## Design Considerations

1. Identify the classes that are expensive to create or need to be cloned frequently.
2. Declare a common prototype interface with a `clone()` method.
3. Implement cloning in each concrete prototype. Prefer copy constructors or explicit copy methods over `Object.clone()`.
4. Decide whether the copy should be shallow or deep, and document the behavior.
5. Consider a prototype registry when clients need to look up prototypes by key.

## Code Example (Java)

### Prototype Base Class

```java
import java.util.ArrayList;
import java.util.List;

public abstract class Shape {
    protected String color;
    protected int x;
    protected int y;
    protected List<String> tags;

    public Shape() {
        this.tags = new ArrayList<>();
    }

    protected Shape(Shape source) {
        this.color = source.color;
        this.x = source.x;
        this.y = source.y;
        this.tags = new ArrayList<>(source.tags); // deep copy
    }

    public abstract Shape clone();

    public abstract void draw();
}
```

### Concrete Prototypes

```java
public class Circle extends Shape {
    private int radius;

    public Circle() {
    }

    public Circle(Circle source) {
        super(source);
        this.radius = source.radius;
    }

    @Override
    public Shape clone() {
        return new Circle(this);
    }

    @Override
    public void draw() {
        System.out.println("Drawing a circle at (" + x + ", " + y + ")");
    }
}

public class Rectangle extends Shape {
    private int width;
    private int height;

    public Rectangle() {
    }

    public Rectangle(Rectangle source) {
        super(source);
        this.width = source.width;
        this.height = source.height;
    }

    @Override
    public Shape clone() {
        return new Rectangle(this);
    }

    @Override
    public void draw() {
        System.out.println("Drawing a rectangle at (" + x + ", " + y + ")");
    }
}
```

### Prototype Registry and Usage

```java
import java.util.HashMap;
import java.util.Map;

public class ShapeRegistry {
    private final Map<String, Shape> prototypes = new HashMap<>();

    public void register(String key, Shape prototype) {
        prototypes.put(key, prototype);
    }

    public Shape create(String key) {
        Shape prototype = prototypes.get(key);
        if (prototype == null) {
            throw new IllegalArgumentException("Unknown prototype: " + key);
        }
        return prototype.clone();
    }
}

public class Main {
    public static void main(String[] args) {
        ShapeRegistry registry = new ShapeRegistry();

        Circle circle = new Circle();
        circle.color = "red";
        circle.x = 10;
        circle.y = 20;
        registry.register("red-circle", circle);

        Shape copy1 = registry.create("red-circle");
        Shape copy2 = registry.create("red-circle");

        copy1.draw();
        copy2.draw();
    }
}
```

```mermaid
classDiagram
    class Shape {
        <<abstract>>
        -String color
        -int x
        -int y
        -List tags
        +clone() Shape
        +draw() void
    }
    class Circle {
        -int radius
        +clone() Shape
        +draw() void
    }
    class Rectangle {
        -int width
        -int height
        +clone() Shape
        +draw() void
    }
    class ShapeRegistry {
        -Map prototypes
        +register(String key, Shape prototype) void
        +create(String key) Shape
    }
    Shape <|-- Circle
    Shape <|-- Rectangle
    ShapeRegistry --> Shape : stores and clones
```

## Related Patterns

- **Abstract Factory** creates objects through factory methods; Prototype can be used when the factory needs to create objects by copying existing ones.
- **Builder** is useful when objects require step-by-step construction; Prototype is useful when a configured object can be copied instead.
- **Memento** stores snapshots of an object's state, which is related to copying state, but Memento is used for restoring state rather than creating new objects.
- **Composite** and **Decorator** structures can be cloned by applying Prototype recursively.
