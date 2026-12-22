# Composite Pattern

## Intent

Compose objects into tree structures to represent part-whole hierarchies. Composite lets clients treat individual objects and compositions of objects uniformly.

## Problem

When you work with a tree-like structure — such as a file system, an organization chart, or a set of UI components — you often need to perform the same operation on both a single item and a group of items. Without a common abstraction, client code must check whether it is handling a leaf or a container, which leads to conditional logic and brittle code.

The Composite pattern introduces a common `Component` interface and a `Composite` class that contains child components. A composite is itself a component, so clients can use it anywhere a leaf can be used.

## When to Use

- When you need to represent part-whole hierarchies of objects.
- When you want clients to treat individual objects and compositions uniformly.
- When your object model is naturally a tree (files and folders, graphics and groups, menus and menu items).
- When you want to add new component types without changing client code.

## When Not to Use

- When your object structure is flat and does not have part-whole relationships.
- When leaf and composite objects have very different contracts, making a shared interface artificial.

## Pros

1. You can work with complex tree structures more conveniently.
2. The client does not need to distinguish between a leaf and a composite.
3. It follows the **Open/Closed Principle**: new leaf or composite types can be introduced without changing existing client code.
4. It follows the **Single Responsibility Principle**: each class focuses on its own part of the hierarchy.

## Cons

1. The shared interface may become too general, making it hard to restrict what operations are valid on a leaf.
2. Some operations are not meaningful for leaves but must still be implemented or handled gracefully.
3. The design can become too abstract for very simple structures.

## Structure

```mermaid
classDiagram
    class Component {
        <<interface>>
        +operation() void
    }
    class Leaf {
        +operation() void
    }
    class Composite {
        -List components
        +add(Component component) void
        +remove(Component component) void
        +getChild(int index) Component
        +operation() void
    }
    Component <|.. Leaf
    Component <|.. Composite
    Composite o-- Component : children
```

The key relationship is that `Composite` both implements `Component` and contains `Component` objects. This recursive structure allows arbitrary tree depths.

```mermaid
sequenceDiagram
    participant Client
    participant Group as Group
    participant Circle
    participant Rectangle
    Client->>Group: draw()
    Group->>Circle: draw()
    Group->>Rectangle: draw()
    Group-->>Client: group drawn
```

## Design Considerations

1. Declare the `Component` interface with operations common to both leaves and composites.
2. Implement leaf classes that perform the actual work.
3. Implement a `Composite` class that holds a collection of child components.
4. Decide whether child-management methods (`add`, `remove`) belong in `Component` or only in `Composite`. Putting them in `Component` gives uniform access but forces leaves to implement unsupported operations.
5. Consider an iterative traversal for very deep trees to avoid stack overflow.
6. Decide whether parent references are needed; they simplify removing a child but create reference cycles.

## Code Example (Java)

### Component Interface

```java
public interface Graphic {
    void draw();
}
```

### Leaf Classes

```java
public class Circle implements Graphic {
    private final int radius;

    public Circle(int radius) {
        this.radius = radius;
    }

    @Override
    public void draw() {
        System.out.println("Drawing a circle with radius " + radius);
    }
}

public class Rectangle implements Graphic {
    private final int width;
    private final int height;

    public Rectangle(int width, int height) {
        this.width = width;
        this.height = height;
    }

    @Override
    public void draw() {
        System.out.println("Drawing a rectangle " + width + "x" + height);
    }
}
```

### Composite Class

```java
import java.util.ArrayList;
import java.util.List;

public class Group implements Graphic {
    private final List<Graphic> children = new ArrayList<>();

    public void add(Graphic graphic) {
        children.add(graphic);
    }

    public void remove(Graphic graphic) {
        children.remove(graphic);
    }

    @Override
    public void draw() {
        System.out.println("Drawing group:");
        for (Graphic child : children) {
            child.draw();
        }
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Circle circle = new Circle(10);
        Rectangle rectangle = new Rectangle(20, 30);

        Group shapes = new Group();
        shapes.add(circle);
        shapes.add(rectangle);

        Group scene = new Group();
        scene.add(shapes);
        scene.add(new Circle(5));

        scene.draw();
    }
}
```

```mermaid
flowchart TD
    Scene["Group (scene)"] --> Shapes["Group (shapes)"]
    Scene --> Circle2["Circle (radius 5)"]
    Shapes --> Circle1["Circle (radius 10)"]
    Shapes --> Rectangle["Rectangle (20x30)"]
    Scene -.->|"draw()"| Shapes
    Scene -.->|"draw()"| Circle2
    Shapes -.->|"draw()"| Circle1
    Shapes -.->|"draw()"| Rectangle
```

## Related Patterns

- **Decorator** also uses a component interface and composition, but it wraps a single component to add responsibilities instead of representing a tree of children.
- **Flyweight** can share leaf objects when many identical leaves are needed.
- **Iterator** can traverse composite structures without exposing their internal representation.
- **Visitor** can perform operations across a composite hierarchy without changing the component classes.
- **Builder** is often used to construct complex composite trees step by step.
