# Factory Method Pattern

Factory Method is a creational design pattern that lets us abstract out the creation logic of specific class instances, so it provides a mechanism for creating objects without exposing the instantiation logic to the client.

There are two main and crucial points in understanding this pattern:

1. Objects are created by calling a factory method instead of calling a constructor.
2. Objects are created through an abstraction, not a concretion.

So in the Factory Method design pattern, we create objects without exposing the creation logic to the caller, and the caller refers to the newly created object through a common interface.

## Intent

Define an interface for creating an object, but let subclasses decide which class to instantiate. Factory Method lets a class defer instantiation to subclasses.

## When to Use

1. When a class cannot anticipate the exact type of objects it needs to create.
2. When subclasses should specify the objects they create.
3. When you want to localize the knowledge of which concrete class to instantiate.
4. When you want to reuse existing objects or caches instead of creating a new instance every time.

## When Not to Use

1. When object creation is simple and unlikely to change — a direct constructor call is clearer.
2. When adding a concrete product requires a new Creator class for every product, which increases the number of classes (the Simple Factory variant avoids this).

## Pros

1. It allows subclasses to choose the type of objects to create.
2. It is simple to implement (simpler than the Builder pattern).
3. It promotes loose coupling by eliminating the need to bind application-specific classes into the code. The code interacts only with the resulting interface or abstract class.
4. **Single Responsibility Principle:** you can move the creation code into one place, making the code easier to maintain.
5. **Open/Closed Principle:** you can introduce new product subtypes without breaking existing client code.

## Cons

1. The Factory Method pattern can expand the total number of classes in a system. Every concrete product also requires a concrete Creator class. The parametrized (Simple) Factory Method avoids this downside.

## Structure

```mermaid
classDiagram
    class Product {
        <<interface>>
        +use() void
    }
    class ConcreteProductA {
        +use() void
    }
    class ConcreteProductB {
        +use() void
    }
    class Creator {
        <<abstract>>
        +factoryMethod() Product
        +someOperation() void
    }
    class ConcreteCreatorA {
        +factoryMethod() Product
    }
    class ConcreteCreatorB {
        +factoryMethod() Product
    }
    Product <|.. ConcreteProductA
    Product <|.. ConcreteProductB
    Creator <|-- ConcreteCreatorA
    Creator <|-- ConcreteCreatorB
    Creator ..> Product : creates
    ConcreteCreatorA ..> ConcreteProductA : instantiates
    ConcreteCreatorB ..> ConcreteProductB : instantiates
```

```mermaid
sequenceDiagram
    participant Client
    participant Creator as ConcreteCreatorA
    participant Product as ConcreteProductA
    Client->>Creator: someOperation()
    Creator->>Creator: factoryMethod()
    Creator->>Product: new ConcreteProductA()
    Creator-->>Client: Product
    Client->>Product: use()
```

## There are two main variants of the pattern:

1. The very popular Simple Factory Method variant (also called Parametrized Factory Method pattern)
2. Classic GoF Factory Method

### Simple (Parametrized) Factory Method

```java
public enum ShapeType {
    RECTANGLE,
    CIRCLE
}

public static Shape createShape(ShapeType shapeType, int width, int height, int strokeThickness) {
    int x = random.nextInt(width);
    int y = random.nextInt(height);

    Color color = new Color(random.nextFloat(), random.nextFloat(), random.nextFloat());

    Shape shape;

    switch (shapeType) {
        case RECTANGLE:
            shape = new Rectangle(x, y, 50, color);
            break;
        case CIRCLE:
            shape = new Circle(x, y, 25, color);
            break;
        default:
            throw new IllegalArgumentException("Unknown shape type: " + shapeType);
    }

    shape.setStrokeThickness(strokeThickness);
    return shape;
}
```

### Classic GoF Factory Method

```java
public interface Transport {
    void deliver();
}

public class Truck implements Transport {
    @Override
    public void deliver() {
        System.out.println("Delivering by road in a box truck");
    }
}

public class Ship implements Transport {
    @Override
    public void deliver() {
        System.out.println("Delivering by sea in a container ship");
    }
}

public abstract class Logistics {
    public abstract Transport createTransport();

    public void planDelivery() {
        Transport transport = createTransport();
        transport.deliver();
    }
}

public class RoadLogistics extends Logistics {
    @Override
    public Transport createTransport() {
        return new Truck();
    }
}

public class SeaLogistics extends Logistics {
    @Override
    public Transport createTransport() {
        return new Ship();
    }
}
```

```mermaid
classDiagram
    class Logistics {
        <<abstract>>
        +createTransport() Transport
        +planDelivery() void
    }
    class RoadLogistics {
        +createTransport() Transport
    }
    class SeaLogistics {
        +createTransport() Transport
    }
    class Transport {
        <<interface>>
        +deliver() void
    }
    class Truck {
        +deliver() void
    }
    class Ship {
        +deliver() void
    }
    Logistics <|-- RoadLogistics
    Logistics <|-- SeaLogistics
    Transport <|.. Truck
    Transport <|.. Ship
    RoadLogistics ..> Truck : creates
    SeaLogistics ..> Ship : creates
    Logistics ..> Transport : uses
```

```mermaid
sequenceDiagram
    participant Client
    participant Logistics as RoadLogistics
    participant Truck
    Client->>Logistics: planDelivery()
    Logistics->>Logistics: createTransport()
    Logistics->>Truck: new Truck()
    Logistics->>Truck: deliver()
    Truck-->>Client: delivery completed
```

## Related Patterns

- **Abstract Factory** is often implemented using Factory Methods, but it creates families of related products.
- **Template Method** can use Factory Methods as one of its steps.
- **Prototype** can replace a Factory Method when creating an object from scratch is expensive and cloning is cheaper.


      
