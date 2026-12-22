# Bridge Pattern

## Intent

Decouple an abstraction from its implementation so that the two can vary independently.

The Bridge pattern turns inheritance into composition by introducing an interface that connects an abstraction hierarchy to an implementation hierarchy.

## Problem

Imagine you have a `Remote` class and two types of remotes: `BasicRemote` and `AdvancedRemote`. You also have different devices: `TV` and `Radio`. If you use inheritance to support every combination, you get a class explosion:

`TVRemote`, `RadioRemote`, `AdvancedTVRemote`, `AdvancedRadioRemote`, and so on.

Every new device or remote type would multiply the number of classes. The Bridge pattern solves this by separating the remote (abstraction) from the device (implementation) and connecting them through composition.

```mermaid
flowchart LR
    subgraph WithoutBridge["Without Bridge: class explosion"]
        A["BasicRemote + TV"] --> E["BasicTVRemote"]
        A2["BasicRemote + Radio"] --> F["BasicRadioRemote"]
        B["AdvancedRemote + TV"] --> G["AdvancedTVRemote"]
        B2["AdvancedRemote + Radio"] --> H["AdvancedRadioRemote"]
    end
    subgraph WithBridge["With Bridge: composition"]
        R["Remote / AdvancedRemote"] --> D["Device interface"]
        D --> TV["TV"]
        D --> Radio["Radio"]
    end
```

## When to Use

- When you want to split a large, monolithic class into an abstraction and an implementation.
- When you need to vary both the abstraction and the implementation independently.
- When a class has multiple orthogonal dimensions of variation (for example, shape and color, or remote and device).
- When you want to avoid a permanent binding between an abstraction and its implementation.

## When Not to Use

- When there is only one implementation and it is unlikely to change.
- When the abstraction and implementation are naturally tightly coupled and do not vary independently.

## Pros

1. You can create platform-independent classes and implementations.
2. The client works with abstractions and does not depend on concrete implementations.
3. It follows the **Open/Closed Principle**: new abstractions and implementations can be added independently.
4. It follows the **Single Responsibility Principle**: each class handles one dimension of variation.
5. It reduces the number of classes caused by combining multiple dimensions.

## Cons

1. The pattern can add complexity to a design that only has a single implementation.
2. It requires an additional indirection layer.

## Structure

```mermaid
classDiagram
    class Abstraction {
        -Implementor implementor
        +operation() void
    }
    class RefinedAbstraction {
        +operation() void
    }
    class Implementor {
        <<interface>>
        +operationImpl() void
    }
    class ConcreteImplementorA {
        +operationImpl() void
    }
    class ConcreteImplementorB {
        +operationImpl() void
    }
    Abstraction <|-- RefinedAbstraction
    Abstraction --> Implementor : delegates to
    Implementor <|.. ConcreteImplementorA
    Implementor <|.. ConcreteImplementorB
```

```mermaid
sequenceDiagram
    participant Client
    participant Remote as AdvancedRemote
    participant Device as Device
    Client->>Remote: mute()
    Remote->>Device: setVolume(0)
    Device-->>Remote: volume updated
    Remote-->>Client: muted
```

## Design Considerations

1. Identify the orthogonal dimensions of variation in your design.
2. Put the high-level control logic in the `Abstraction` hierarchy.
3. Put the low-level platform-specific operations in the `Implementor` hierarchy.
4. Keep a reference from the `Abstraction` to an `Implementor`.
5. Let clients provide the concrete implementor, usually through the abstraction's constructor.

## Code Example (Java)

### Implementor

```java
public interface Device {
    void turnOn();
    void turnOff();
    void setVolume(int percent);
    int getVolume();
}
```

### Concrete Implementors

```java
public class TV implements Device {
    private int volume = 30;

    @Override
    public void turnOn() {
        System.out.println("TV is on");
    }

    @Override
    public void turnOff() {
        System.out.println("TV is off");
    }

    @Override
    public void setVolume(int percent) {
        volume = Math.max(0, Math.min(100, percent));
        System.out.println("TV volume set to " + volume);
    }

    @Override
    public int getVolume() {
        return volume;
    }
}

public class Radio implements Device {
    private int volume = 20;

    @Override
    public void turnOn() {
        System.out.println("Radio is on");
    }

    @Override
    public void turnOff() {
        System.out.println("Radio is off");
    }

    @Override
    public void setVolume(int percent) {
        volume = Math.max(0, Math.min(100, percent));
        System.out.println("Radio volume set to " + volume);
    }

    @Override
    public int getVolume() {
        return volume;
    }
}
```

### Abstraction and Refined Abstraction

```java
public class Remote {
    protected final Device device;

    public Remote(Device device) {
        this.device = device;
    }

    public void turnOn() {
        device.turnOn();
    }

    public void turnOff() {
        device.turnOff();
    }
}

public class AdvancedRemote extends Remote {
    public AdvancedRemote(Device device) {
        super(device);
    }

    public void mute() {
        device.setVolume(0);
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Device tv = new TV();
        Remote remote = new AdvancedRemote(tv);

        remote.turnOn();
        ((AdvancedRemote) remote).mute();
        remote.turnOff();
    }
}
```

```mermaid
classDiagram
    class Remote {
        -Device device
        +turnOn() void
        +turnOff() void
    }
    class AdvancedRemote {
        +mute() void
    }
    class Device {
        <<interface>>
        +turnOn() void
        +turnOff() void
        +setVolume(int percent) void
        +getVolume() int
    }
    class TV {
        +turnOn() void
        +turnOff() void
        +setVolume(int percent) void
        +getVolume() int
    }
    class Radio {
        +turnOn() void
        +turnOff() void
        +setVolume(int percent) void
        +getVolume() int
    }
    Remote <|-- AdvancedRemote
    Remote --> Device : uses
    Device <|.. TV
    Device <|.. Radio
```

## Related Patterns

- **State** has a similar structure, but the abstraction's state changes internally while Bridge keeps the implementation fixed by the client.
- **Strategy** also uses composition, but Strategy usually swaps algorithms, while Bridge separates a hierarchy from its implementation platform.
- **Abstract Factory** can create and configure the concrete implementors for a Bridge.
- **Adapter** makes unrelated interfaces work together; Bridge is designed up front to let two hierarchies vary independently.
