# Liskov Substitution Principle (LSP)

Functions that use pointers or references to base classes must be able to use objects of derived classes without knowing it.

In practice: a subclass must be usable wherever its superclass is expected without breaking the program.

## Violation

`Vehicle` declares `refuel()`, forcing `ElectricCar` to implement an operation that does not make sense for it. A service method that calls `vehicle.refuel()` fails when given an electric car.

```mermaid
classDiagram
    class Vehicle {
        <<abstract>>
        +refuel() void
        +move() void
    }
    class PetrolCar {
        +refuel() void
        +move() void
    }
    class ElectricCar {
        +refuel() void
        +move() void
    }
    Vehicle <|-- PetrolCar
    Vehicle <|-- ElectricCar
    note for ElectricCar "Forced to implement refuel(), which violates its contract"
```

```java
abstract class Vehicle {
    abstract void refuel();
    abstract void move();
}

class ElectricCar extends Vehicle {
    @Override
    void refuel() {
        throw new UnsupportedOperationException("Electric cars do not refuel");
    }

    @Override
    void move() {
        System.out.println("Moving...");
    }
}

class PetrolCar extends Vehicle {
    @Override
    void refuel() {
        System.out.println("Refilling petrol...");
    }

    @Override
    void move() {
        System.out.println("Moving...");
    }
}

class VehicleService {
    void serviceVehicle(Vehicle vehicle) {
        vehicle.refuel(); // Fails for ElectricCar
        // Other servicing activities
    }
}
```

## Refactored Design

Keep only behavior that all vehicles share in `Vehicle`. Separate refueling and charging into their own interfaces.

```mermaid
classDiagram
    class Vehicle {
        <<abstract>>
        +move() void
    }
    class Refuelable {
        <<interface>>
        +refuel() void
    }
    class Chargeable {
        <<interface>>
        +charge() void
    }
    class PetrolCar {
        +refuel() void
        +move() void
    }
    class ElectricCar {
        +charge() void
        +move() void
    }
    class VehicleService {
        +serviceVehicle(Vehicle vehicle) void
        +refuel(Refuelable vehicle) void
    }
    Vehicle <|-- PetrolCar
    Vehicle <|-- ElectricCar
    Refuelable <|.. PetrolCar
    Chargeable <|.. ElectricCar
    VehicleService --> Vehicle
    VehicleService --> Refuelable
```

```java
abstract class Vehicle {
    abstract void move();
}

interface Refuelable {
    void refuel();
}

interface Chargeable {
    void charge();
}

class PetrolCar extends Vehicle implements Refuelable {
    @Override
    public void refuel() {
        System.out.println("Refilling petrol...");
    }

    @Override
    void move() {
        System.out.println("Moving...");
    }
}

class ElectricCar extends Vehicle implements Chargeable {
    @Override
    public void charge() {
        System.out.println("Charging battery...");
    }

    @Override
    void move() {
        System.out.println("Moving...");
    }
}

class VehicleService {
    void serviceVehicle(Vehicle vehicle) {
        vehicle.move();
    }

    void refuel(Refuelable vehicle) {
        vehicle.refuel();
    }
}
```

```mermaid
sequenceDiagram
    participant Service as VehicleService
    participant Petrol as PetrolCar
    participant Electric as ElectricCar
    Service->>Petrol: serviceVehicle()
    Petrol->>Petrol: move()
    Service->>Electric: serviceVehicle()
    Electric->>Electric: move()
    Service->>Petrol: refuel()
    Petrol-->>Service: refueled
```

## Benefits

- Every subclass can replace its base class without surprising the client.
- Capabilities are modeled explicitly through interfaces.
- Clients depend only on the capabilities they actually use.
