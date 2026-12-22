# Design Patterns

A collection of notes, Java examples, and Mermaid diagrams covering the Gang of Four (GoF) design patterns and related software design principles.

## Overview

```mermaid
flowchart TD
    Root["Design Patterns"] --> Creational["Creational"]
    Root --> Structural["Structural"]
    Root --> Behavioral["Behavioral"]
    Root --> SOLID["SOLID Principles"]
    Root --> Beyond["Beyond GoF"]
    Root --> More["Architecture & UML"]
    Beyond --> B2["GRASP, Architectural, Enterprise, Resilience, Distributed, Concurrency, Integration"]
    Creational --> C1["Singleton, Factory Method, Abstract Factory, Builder, Prototype"]
    Structural --> S1["Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy"]
    Behavioral --> B1["Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor"]
    SOLID --> P1["SRP, OCP, LSP, ISP, DIP"]
    More --> M1["GoF story, Hallmarks of Good Architecture, UML Diagrams"]
```

## Design Pattern Categories

- [Creational Design Patterns](<./Creational Design Patterns.md>) — object creation mechanisms.
- [Structural Design Patterns](<./Structural Design Patterns.md>) — composing classes and objects.
- [Behavioral Design Patterns](<./Behavioral Design Patterns.md>) — interaction and responsibility distribution.

## Beyond GoF Design Patterns

The GoF 23 are complete, but the wider software design space also includes GRASP, architectural, enterprise, resilience, distributed, concurrency, and integration patterns.

See [Beyond GoF Design Patterns](<./Beyond GoF Design Patterns.md>) for the full sorted catalog — every catalog entry links to a full page, with 93 deep-dive pages in total covering:

- [GRASP Principles](<./Beyond GoF/GRASP/GRASP Principles.md>)
- Additional creational and behavioral: [Simple Factory](<./Beyond GoF/Creational/Simple Factory Pattern.md>), [Object Pool](<./Beyond GoF/Creational/Object Pool Pattern.md>), [Multiton](<./Beyond GoF/Creational/Multiton Pattern.md>), [Lazy Initialization](<./Beyond GoF/Creational/Lazy Initialization Pattern.md>), [Service Locator](<./Beyond GoF/Creational/Service Locator Pattern.md>), [Null Object](<./Beyond GoF/Behavioral/Null Object Pattern.md>), [Specification](<./Beyond GoF/Behavioral/Specification Pattern.md>), [Special Case](<./Beyond GoF/Behavioral/Special Case Pattern.md>), [Context Object](<./Beyond GoF/Behavioral/Context Object Pattern.md>)
- Architectural: [MVC](<./Beyond GoF/Architectural/MVC Pattern.md>), [MVP](<./Beyond GoF/Architectural/MVP Pattern.md>), [MVVM](<./Beyond GoF/Architectural/MVVM Pattern.md>), [Dependency Injection](<./Beyond GoF/Architectural/Dependency Injection Pattern.md>), [Layered](<./Beyond GoF/Architectural/Layered Architecture Pattern.md>), [Hexagonal](<./Beyond GoF/Architectural/Hexagonal Architecture Pattern.md>), [Clean Architecture](<./Beyond GoF/Architectural/Clean Architecture Pattern.md>), [Event-Driven](<./Beyond GoF/Architectural/Event-Driven Architecture Pattern.md>), [Pipe and Filter](<./Beyond GoF/Architectural/Pipe and Filter Pattern.md>), [Microservices](<./Beyond GoF/Architectural/Microservices Pattern.md>), [Client-Server](<./Beyond GoF/Architectural/Client-Server Pattern.md>), [Broker](<./Beyond GoF/Architectural/Broker Pattern.md>), [Blackboard](<./Beyond GoF/Architectural/Blackboard Pattern.md>), [Backends for Frontends](<./Beyond GoF/Architectural/Backends for Frontends Pattern.md>)
- Enterprise: [Repository](<./Beyond GoF/Enterprise/Repository Pattern.md>), [Unit of Work](<./Beyond GoF/Enterprise/Unit of Work Pattern.md>), [Service Layer](<./Beyond GoF/Enterprise/Service Layer Pattern.md>), [DTO](<./Beyond GoF/Enterprise/Data Transfer Object Pattern.md>), [Data Mapper](<./Beyond GoF/Enterprise/Data Mapper Pattern.md>), [Active Record](<./Beyond GoF/Enterprise/Active Record Pattern.md>), [Identity Map](<./Beyond GoF/Enterprise/Identity Map Pattern.md>), [Lazy Load](<./Beyond GoF/Enterprise/Lazy Load Pattern.md>), [Gateway](<./Beyond GoF/Enterprise/Gateway Pattern.md>), [Value Object](<./Beyond GoF/Enterprise/Value Object Pattern.md>), [Query Object](<./Beyond GoF/Enterprise/Query Object Pattern.md>), [Transaction Script](<./Beyond GoF/Enterprise/Transaction Script Pattern.md>), [Table Data Gateway](<./Beyond GoF/Enterprise/Table Data Gateway Pattern.md>), [Row Data Gateway](<./Beyond GoF/Enterprise/Row Data Gateway Pattern.md>), [Domain Model](<./Beyond GoF/Enterprise/Domain Model Pattern.md>)
- Resilience and cloud: [Circuit Breaker](<./Beyond GoF/Resilience/Circuit Breaker Pattern.md>), [Retry](<./Beyond GoF/Resilience/Retry Pattern.md>), [Bulkhead](<./Beyond GoF/Resilience/Bulkhead Pattern.md>), [Timeout](<./Beyond GoF/Resilience/Timeout Pattern.md>), [Rate Limiter](<./Beyond GoF/Resilience/Rate Limiter Pattern.md>), [Throttling](<./Beyond GoF/Resilience/Throttling Pattern.md>), [Fallback](<./Beyond GoF/Resilience/Fallback Pattern.md>), [Cache-Aside](<./Beyond GoF/Resilience/Cache-Aside Pattern.md>), [Sidecar](<./Beyond GoF/Resilience/Sidecar Pattern.md>), [Ambassador](<./Beyond GoF/Resilience/Ambassador Pattern.md>), [Strangler Fig](<./Beyond GoF/Resilience/Strangler Fig Pattern.md>), [Service Registry](<./Beyond GoF/Resilience/Service Registry Pattern.md>), [Queue-Based Load Leveling](<./Beyond GoF/Resilience/Queue-Based Load Leveling Pattern.md>), [Compensating Transaction](<./Beyond GoF/Resilience/Compensating Transaction Pattern.md>), [Outbox](<./Beyond GoF/Resilience/Outbox Pattern.md>)
- Distributed: [Saga](<./Beyond GoF/Distributed/Saga Pattern.md>), [CQRS](<./Beyond GoF/Distributed/CQRS Pattern.md>), [Event Sourcing](<./Beyond GoF/Distributed/Event Sourcing Pattern.md>), [API Gateway](<./Beyond GoF/Distributed/API Gateway Pattern.md>), [Database per Service](<./Beyond GoF/Distributed/Database per Service Pattern.md>), [Event Bus](<./Beyond GoF/Distributed/Event Bus Pattern.md>), [Process Manager](<./Beyond GoF/Distributed/Process Manager Pattern.md>), [Idempotent Consumer](<./Beyond GoF/Distributed/Idempotent Consumer Pattern.md>), [Distributed Lock](<./Beyond GoF/Distributed/Distributed Lock Pattern.md>), [Leader Election](<./Beyond GoF/Distributed/Leader Election Pattern.md>)
- Concurrency: [Thread Pool](<./Beyond GoF/Concurrency/Thread Pool Pattern.md>), [Producer-Consumer](<./Beyond GoF/Concurrency/Producer-Consumer Pattern.md>), [Read-Write Lock](<./Beyond GoF/Concurrency/Read-Write Lock Pattern.md>), [Active Object](<./Beyond GoF/Concurrency/Active Object Pattern.md>), [Monitor Object](<./Beyond GoF/Concurrency/Monitor Object Pattern.md>), [Balking](<./Beyond GoF/Concurrency/Balking Pattern.md>), [Guarded Suspension](<./Beyond GoF/Concurrency/Guarded Suspension Pattern.md>), [Reactor](<./Beyond GoF/Concurrency/Reactor Pattern.md>), [Proactor](<./Beyond GoF/Concurrency/Proactor Pattern.md>), [Half-Sync/Half-Async](<./Beyond GoF/Concurrency/Half-Sync-Half-Async Pattern.md>), [Leader/Follower](<./Beyond GoF/Concurrency/Leader-Follower Pattern.md>), [Scheduler](<./Beyond GoF/Concurrency/Scheduler Pattern.md>), [Thread-Specific Storage](<./Beyond GoF/Concurrency/Thread-Specific Storage Pattern.md>)
- Integration: [Message Channel](<./Beyond GoF/Integration/Message Channel Pattern.md>), [Message Router](<./Beyond GoF/Integration/Message Router Pattern.md>), [Message Translator](<./Beyond GoF/Integration/Message Translator Pattern.md>), [Content Enricher](<./Beyond GoF/Integration/Content Enricher Pattern.md>), [Content Filter](<./Beyond GoF/Integration/Content Filter Pattern.md>), [Splitter](<./Beyond GoF/Integration/Splitter Pattern.md>), [Aggregator](<./Beyond GoF/Integration/Aggregator Pattern.md>), [Resequencer](<./Beyond GoF/Integration/Resequencer Pattern.md>), [Dead Letter Channel](<./Beyond GoF/Integration/Dead Letter Channel Pattern.md>), [Competing Consumers](<./Beyond GoF/Integration/Competing Consumers Pattern.md>)
- Functional: [Maybe/Option](<./Beyond GoF/Functional/Maybe Option Pattern.md>), [Either/Result](<./Beyond GoF/Functional/Either Result Pattern.md>), [Monad](<./Beyond GoF/Functional/Monad Pattern.md>), [Functor](<./Beyond GoF/Functional/Functor Pattern.md>), [Lens](<./Beyond GoF/Functional/Lens Pattern.md>), [Pipeline](<./Beyond GoF/Functional/Pipeline Pattern.md>)

## Gang of Four — 23 Patterns

| Category | Pattern | Intent |
| --- | --- | --- |
| Creational | [Singleton](<./Creational/Singleton Pattern.md>) | Ensure a class has exactly one instance. |
| Creational | [Factory Method](<./Creational/Factory Method Pattern.md>) | Defer object creation to subclasses. |
| Creational | [Abstract Factory](<./Creational/Abstract Factory Pattern.md>) | Create families of related products. |
| Creational | [Builder](<./Creational/Builder Pattern.md>) | Construct complex objects step by step. |
| Creational | [Prototype](<./Creational/Prototype Pattern.md>) | Create new objects by cloning prototypes. |
| Structural | [Adapter](<./Structural/Adapter Pattern.md>) | Make incompatible interfaces work together. |
| Structural | [Bridge](<./Structural/Bridge Pattern.md>) | Separate abstraction from implementation. |
| Structural | [Composite](<./Structural/Composite Pattern.md>) | Compose objects into tree structures. |
| Structural | [Decorator](<./Structural/Decorator Pattern.md>) | Add responsibilities dynamically. |
| Structural | [Facade](<./Structural/Facade Pattern.md>) | Simplify access to a complex subsystem. |
| Structural | [Flyweight](<./Structural/Flyweight Pattern.md>) | Share state to support many objects efficiently. |
| Structural | [Proxy](<./Structural/Proxy Pattern.md>) | Control access to another object. |
| Behavioral | [Chain of Responsibility](<./Behavioral/Chain of Responsibility Pattern.md>) | Pass a request along a chain of handlers. |
| Behavioral | [Command](<./Behavioral/Command Pattern.md>) | Encapsulate a request as an object. |
| Behavioral | [Interpreter](<./Behavioral/Interpreter Pattern.md>) | Interpret a small grammar as an expression tree. |
| Behavioral | [Iterator](<./Behavioral/Iterator Pattern.md>) | Traverse a collection without exposing its structure. |
| Behavioral | [Mediator](<./Behavioral/Mediator Pattern.md>) | Centralize communication between objects. |
| Behavioral | [Memento](<./Behavioral/Memento Pattern.md>) | Save and restore object state. |
| Behavioral | [Observer](<./Behavioral/Observer Pattern.md>) | Notify subscribers automatically when state changes. |
| Behavioral | [State](<./Behavioral/State Pattern.md>) | Change behavior when internal state changes. |
| Behavioral | [Strategy](<./Behavioral/Strategy Pattern.md>) | Select interchangeable algorithms at runtime. |
| Behavioral | [Template Method](<./Behavioral/Template Method Pattern.md>) | Define an algorithm skeleton with customizable steps. |
| Behavioral | [Visitor](<./Behavioral/Visitor Pattern.md>) | Add operations over an object structure. |

## SOLID Principles

- [Single Responsibility Principle (SRP)](<./SOLID/SRP.md>)
- [Open/Closed Principle (OCP)](<./SOLID/OCP.md>)
- [Liskov Substitution Principle (LSP)](<./SOLID/LSP.md>)
- [Interface Segregation Principle (ISP)](<./SOLID/ISP.md>)
- [Dependency Inversion Principle (DIP)](<./SOLID/DIP.md>)

## Additional Reading

- [Beyond GoF Design Patterns](<./Beyond GoF Design Patterns.md>)
- [Gang of Four (GoF) story](<./Gang of Four (GoF) story .md>)
- [Hallmarks of Good Architecture](<./Hallmarks of Good Architecture.md>)
- [UML Diagrams](<./UML Diagrams.md>)

## Pattern Relationships

```mermaid
flowchart LR
    subgraph Creation
        Singleton
        FactoryMethod["Factory Method"]
        AbstractFactory["Abstract Factory"]
        Builder
        Prototype
    end
    subgraph Structure
        Adapter
        Bridge
        Composite
        Decorator
        Facade
        Flyweight
        Proxy
    end
    subgraph Behavior
        ChainOfResponsibility["Chain of Responsibility"]
        Command
        Interpreter
        Iterator
        Mediator
        Memento
        Observer
        State
        Strategy
        TemplateMethod["Template Method"]
        Visitor
    end
    AbstractFactory --> FactoryMethod
    Composite --> Iterator
    Composite --> Visitor
    Decorator --> Composite
    Proxy --> Decorator
    Command --> Memento
    State --> Strategy
    Mediator --> Observer
    TemplateMethod --> FactoryMethod
```
