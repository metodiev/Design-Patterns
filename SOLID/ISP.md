# Interface Segregation Principle (ISP)

Clients should not be forced to depend upon interfaces that they do not use.

Prefer small, focused interfaces over one large "fat" interface.

## Violation

`RobotWorker` is forced to implement `eat()`, even though a robot does not eat. The `Worker` interface bundles two unrelated capabilities.

```mermaid
classDiagram
    class Worker {
        <<interface>>
        +eat() void
        +work() void
    }
    class HumanWorker {
        +eat() void
        +work() void
    }
    class RobotWorker {
        +eat() void
        +work() void
    }
    Worker <|.. HumanWorker
    Worker <|.. RobotWorker
    note for RobotWorker "Forced to implement eat()"
```

```java
public interface Worker {
    void eat();
    void work();
}

public class HumanWorker implements Worker {
    @Override
    public void eat() {
        System.out.println("Human is eating");
    }

    @Override
    public void work() {
        System.out.println("Human is working");
    }
}

public class RobotWorker implements Worker {
    @Override
    public void eat() {
        throw new UnsupportedOperationException("Robots do not eat");
    }

    @Override
    public void work() {
        System.out.println("Robot is working");
    }
}
```

## Refactored Design

Split the interface into `Workable` and `Eatable`. Each class implements only the interfaces it needs.

```mermaid
classDiagram
    class Workable {
        <<interface>>
        +work() void
    }
    class Eatable {
        <<interface>>
        +eat() void
    }
    class HumanWorker {
        +work() void
        +eat() void
    }
    class RobotWorker {
        +work() void
    }
    Workable <|.. HumanWorker
    Eatable <|.. HumanWorker
    Workable <|.. RobotWorker
```

```java
public interface Workable {
    void work();
}

public interface Eatable {
    void eat();
}

public class HumanWorker implements Workable, Eatable {
    @Override
    public void work() {
        System.out.println("Human is working");
    }

    @Override
    public void eat() {
        System.out.println("Human is eating");
    }
}

public class RobotWorker implements Workable {
    @Override
    public void work() {
        System.out.println("Robot is working");
    }
}
```

## Benefits

- Clients depend only on the methods they actually use.
- Classes do not need to implement unsupported methods.
- Interfaces are easier to understand, test, and reuse.

```mermaid
flowchart LR
    A["Workable"] --> C["HumanWorker"]
    A --> D["RobotWorker"]
    B["Eatable"] --> C
    C --> E["work() and eat()"]
    D --> F["work() only"]
``` 
