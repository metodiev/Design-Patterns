# Flyweight Pattern

## Intent

Use sharing to support large numbers of fine-grained objects efficiently.

The Flyweight pattern reduces memory usage by sharing common parts of object state among multiple objects instead of storing the same data in every instance.

## Problem

Imagine a game forest with a million trees. Each tree has a type (name, color, texture), and a position (`x`, `y`). Storing the full texture and name for every tree would consume a huge amount of memory, even though most trees share the same type.

The Flyweight pattern splits state into two parts:

- **Intrinsic state:** shared, immutable data that belongs to the flyweight (for example, tree name, color, and texture).
- **Extrinsic state:** unique context data that is passed in by the client when needed (for example, the tree's `x` and `y` coordinates).

```mermaid
flowchart LR
    subgraph Shared["Shared intrinsic state"]
        FT["TreeType: Oak / Green / oak.png"]
    end
    subgraph Contexts["Extrinsic context"]
        T1["Tree at (10, 20)"]
        T2["Tree at (30, 40)"]
        T3["Tree at (50, 60)"]
    end
    T1 --> FT
    T2 --> FT
    T3 --> FT
```

## When to Use

- When your application creates a huge number of similar objects.
- When objects consume a lot of memory and most of their state can be shared.
- When most object state can be made extrinsic and passed in at runtime.
- When many groups of objects can be represented by a small number of shared instances.

## When Not to Use

- When the number of objects is small and memory is not a concern.
- When objects have little or no shareable state.
- When the complexity of separating intrinsic and extrinsic state outweighs the memory savings.

## Pros

1. You can save a significant amount of RAM when there are many similar objects.
2. Shared objects can be cached and reused.
3. It keeps intrinsic state immutable, which improves safety.

## Cons

1. The code becomes more complex because state is split into intrinsic and extrinsic parts.
2. Extrinsic state must be recalculated or passed around by the client.
3. Managing the flyweight factory and its cache requires care.

## Structure

```mermaid
classDiagram
    class FlyweightFactory {
        -Map flyweights
        +getFlyweight(String key) Flyweight
    }
    class Flyweight {
        <<interface>>
        +operation(String extrinsicState) void
    }
    class ConcreteFlyweight {
        -String intrinsicState
        +operation(String extrinsicState) void
    }
    class Client {
        -Flyweight flyweight
        -String extrinsicState
        +operation() void
    }
    FlyweightFactory --> Flyweight : caches
    Flyweight <|.. ConcreteFlyweight
    Client --> Flyweight : uses
    Client --> FlyweightFactory : requests
```

```mermaid
sequenceDiagram
    participant Client
    participant Factory as TreeFactory
    participant Type as TreeType
    Client->>Factory: getTreeType("oak", "green")
    alt type exists in cache
        Factory-->>Client: cached TreeType
    else new type
        Factory->>Type: new TreeType("oak", "green", "oak.png")
        Factory->>Factory: cache.put(key, type)
        Factory-->>Client: new TreeType
    end
    Client->>Type: draw(x, y)
    Type-->>Client: rendered at (x, y)
```

## Design Considerations

1. Identify the intrinsic state that can be shared and make it immutable.
2. Identify the extrinsic state and pass it to flyweight methods instead of storing it.
3. Create a flyweight factory that caches and reuses flyweight instances.
4. Make the flyweight factory thread-safe if flyweights are requested concurrently.
5. Limit the cache size if the number of distinct flyweights can grow without bound.
6. Use `ConcurrentHashMap` or explicit synchronization for the factory in multi-threaded environments.

## Code Example (Java)

### Flyweight (Intrinsic State)

```java
public final class TreeType {
    private final String name;
    private final String color;
    private final String texture;

    public TreeType(String name, String color, String texture) {
        this.name = name;
        this.color = color;
        this.texture = texture;
    }

    public void draw(int x, int y) {
        System.out.println("Drawing " + name + " (" + color + ") at (" + x + ", " + y + ")");
    }
}
```

### Flyweight Factory

```java
import java.util.HashMap;
import java.util.Map;

public class TreeFactory {
    private final Map<String, TreeType> treeTypes = new HashMap<>();

    public TreeType getTreeType(String name, String color, String texture) {
        String key = name + "|" + color + "|" + texture;
        return treeTypes.computeIfAbsent(key, k -> new TreeType(name, color, texture));
    }
}
```

### Extrinsic State Holder

```java
public class Tree {
    private final int x;
    private final int y;
    private final TreeType type;

    public Tree(int x, int y, TreeType type) {
        this.x = x;
        this.y = y;
        this.type = type;
    }

    public void draw() {
        type.draw(x, y);
    }
}
```

### Usage

```java
public class Forest {
    private final TreeFactory factory = new TreeFactory();
    private final java.util.List<Tree> trees = new java.util.ArrayList<>();

    public void plantTree(int x, int y, String name, String color, String texture) {
        TreeType type = factory.getTreeType(name, color, texture);
        trees.add(new Tree(x, y, type));
    }

    public void draw() {
        for (Tree tree : trees) {
            tree.draw();
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Forest forest = new Forest();
        for (int i = 0; i < 10; i++) {
            forest.plantTree(i * 10, i * 20, "Oak", "Green", "oak.png");
        }
        forest.draw();
    }
}
```

All ten trees share a single `TreeType` instance; each `Tree` stores only its coordinates and a reference to that shared flyweight.

```mermaid
classDiagram
    class TreeFactory {
        -Map treeTypes
        +getTreeType(String name, String color, String texture) TreeType
    }
    class TreeType {
        -String name
        -String color
        -String texture
        +draw(int x, int y) void
    }
    class Tree {
        -int x
        -int y
        -TreeType type
        +draw() void
    }
    class Forest {
        -TreeFactory factory
        -List trees
        +plantTree(int x, int y, String name, String color, String texture) void
        +draw() void
    }
    TreeFactory --> TreeType : caches
    Tree --> TreeType : shares
    Forest --> TreeFactory : uses
    Forest --> Tree : contains
```

## Related Patterns

- **Composite** can use Flyweight to share leaf objects in a tree structure.
- **Factory Method** and **Singleton** are often used to implement the flyweight factory.
- **State** objects can be implemented as flyweights when they are stateless and shared.
- **Prototype** creates new objects by cloning; Flyweight avoids creating new objects by sharing them.
