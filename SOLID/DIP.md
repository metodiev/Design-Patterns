# Dependency Inversion Principle (DIP)

High-level modules should not depend on low-level modules. Both should depend on abstractions.

Abstractions should not depend on details. Details should depend on abstractions.

In short: **depend upon abstractions, not concretions.**

## How to Apply DIP

1. Identify direct dependencies between high-level and low-level modules in your code.
2. Introduce an interface or abstract class to decouple these modules.
3. Modify the high-level module to depend on the abstraction, not on the low-level module.
4. Implement the abstraction in each low-level module.
5. Use dependency injection to provide the low-level module to the high-level module.

## Violation

`Switch` (the high-level module) depends directly on `LightBulb` (the low-level module). Switching to another device requires modifying `Switch`.

```mermaid
classDiagram
    class Switch {
        -LightBulb lightBulb
        -boolean isOn
        +Switch(LightBulb lightBulb)
        +toggle() void
    }
    class LightBulb {
        +turnOn() void
        +turnOff() void
    }
    Switch --> LightBulb : depends on concrete class
```

```java
class LightBulb {
    void turnOn() {
        System.out.println("Light bulb turned on");
    }

    void turnOff() {
        System.out.println("Light bulb turned off");
    }
}

class Switch {
    private final LightBulb lightBulb;
    private boolean isOn = false;

    public Switch(LightBulb lightBulb) {
        this.lightBulb = lightBulb;
    }

    void toggle() {
        if (isOn) {
            lightBulb.turnOff();
            isOn = false;
            System.out.println("Switched off");
        } else {
            lightBulb.turnOn();
            isOn = true;
            System.out.println("Switched on");
        }
    }
}
```

## Solution

Create a `Switchable` abstraction. `Switch` depends on `Switchable`, and concrete devices implement it.

```mermaid
classDiagram
    class Switch {
        -Switchable device
        -boolean isOn
        +Switch(Switchable device)
        +toggle() void
    }
    class Switchable {
        <<interface>>
        +turnOn() void
        +turnOff() void
    }
    class LightBulb {
        +turnOn() void
        +turnOff() void
    }
    class Fan {
        +turnOn() void
        +turnOff() void
    }
    Switch --> Switchable : depends on abstraction
    Switchable <|.. LightBulb
    Switchable <|.. Fan
```

```java
public interface Switchable {
    void turnOn();
    void turnOff();
}

public class LightBulb implements Switchable {
    @Override
    public void turnOn() {
        System.out.println("Light bulb turned on");
    }

    @Override
    public void turnOff() {
        System.out.println("Light bulb turned off");
    }
}

public class Fan implements Switchable {
    @Override
    public void turnOn() {
        System.out.println("Fan turned on");
    }

    @Override
    public void turnOff() {
        System.out.println("Fan turned off");
    }
}

public class Switch {
    private final Switchable device;
    private boolean isOn = false;

    public Switch(Switchable device) {
        this.device = device;
    }

    public void toggle() {
        if (isOn) {
            device.turnOff();
            isOn = false;
            System.out.println("Switched off");
        } else {
            device.turnOn();
            isOn = true;
            System.out.println("Switched on");
        }
    }
}
```

### Dependency Injection

```java
public class Main {
    public static void main(String[] args) {
        Switchable bulb = new LightBulb();
        Switch lightSwitch = new Switch(bulb);
        lightSwitch.toggle();

        Switchable fan = new Fan();
        Switch fanSwitch = new Switch(fan);
        fanSwitch.toggle();
    }
}
```

```mermaid
sequenceDiagram
    participant Main
    participant Switch
    participant Device as Switchable
    Main->>Main: new LightBulb()
    Main->>Switch: new Switch(bulb)
    Main->>Switch: toggle()
    Switch->>Device: turnOn()
    Device-->>Switch: device turned on
```

## Benefits

- High-level modules are independent of low-level implementation details.
- Concrete implementations can be replaced without changing high-level code.
- Dependencies are explicit and easy to mock in tests.
- It supports the **Open/Closed Principle** and testable architecture.
