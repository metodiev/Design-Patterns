# Beyond GoF Design Patterns

The [Gang of Four (GoF) 23 design patterns](<./Gang of Four (GoF) story .md>) are fully covered in this repository. However, **"all software design patterns" is not a finite, official list**. Design patterns also exist for enterprise architecture, distributed systems, concurrency, resilience, integration, and responsibility assignment.

This catalog organizes the most widely recognized non-GoF patterns into families. Every pattern listed below now links to a full deep-dive page with Java examples and Mermaid diagrams.

## Landscape

```mermaid
flowchart TD
    Root["Beyond GoF Design Patterns"] --> GRASP["GRASP Principles"]
    Root --> C["Additional Creational"]
    Root --> B["Additional Behavioral"]
    Root --> A["Architectural"]
    Root --> E["Enterprise"]
    Root --> R["Resilience"]
    Root --> D["Distributed"]
    Root --> CO["Concurrency"]
    Root --> I["Integration (Enterprise Integration Patterns)"]
    Root --> F["Functional Patterns"]
    GRASP --> G1["Responsibility assignment"]
    C --> C1["Simple Factory, Object Pool, Multiton, Lazy Initialization"]
    B --> B1["Null Object, Specification, Special Case"]
    A --> A1["MVC, MVP, MVVM, Dependency Injection, Layered, Hexagonal"]
    E --> E1["Repository, Unit of Work, Service Layer, DTO, Data Mapper"]
    R --> R1["Circuit Breaker, Retry, Bulkhead, Timeout, Rate Limiter"]
    D --> D1["Saga, CQRS, Event Sourcing, API Gateway, Outbox"]
    CO --> CO1["Thread Pool, Producer-Consumer, Read-Write Lock, Active Object"]
    I --> I1["Message Channel, Router, Aggregator, Splitter, Process Manager"]
    F --> F1["Maybe/Option, Either, Monad, Lens"]
```

## Complete GoF Coverage

The original 23 GoF patterns are documented in the category indexes:

- [Creational Design Patterns](<./Creational Design Patterns.md>) — 5 patterns.
- [Structural Design Patterns](<./Structural Design Patterns.md>) — 7 patterns.
- [Behavioral Design Patterns](<./Behavioral Design Patterns.md>) — 11 patterns.

## GRASP Principles

GRASP (General Responsibility Assignment Software Patterns) answers **which class should own a responsibility**.

| Pattern | Summary | Deep Dive |
| --- | --- | --- |
| Information Expert | Assign responsibility to the class with the information needed. | [GRASP Principles](<./Beyond GoF/GRASP/GRASP Principles.md>) |
| Creator | Create objects in the class that contains or closely uses them. | [GRASP Principles](<./Beyond GoF/GRASP/GRASP Principles.md>) |
| Controller | Route system events through a controller. | [GRASP Principles](<./Beyond GoF/GRASP/GRASP Principles.md>) |
| Low Coupling | Minimize dependencies between classes. | [GRASP Principles](<./Beyond GoF/GRASP/GRASP Principles.md>) |
| High Cohesion | Keep related responsibilities together. | [GRASP Principles](<./Beyond GoF/GRASP/GRASP Principles.md>) |
| Indirection | Introduce an intermediary to decouple components. | [GRASP Principles](<./Beyond GoF/GRASP/GRASP Principles.md>) |
| Polymorphism | Handle variations through polymorphic behavior. | [GRASP Principles](<./Beyond GoF/GRASP/GRASP Principles.md>) |
| Protected Variations | Shield clients from variation with stable interfaces. | [GRASP Principles](<./Beyond GoF/GRASP/GRASP Principles.md>) |
| Pure Fabrication | Create artificial classes to improve coupling and cohesion. | [GRASP Principles](<./Beyond GoF/GRASP/GRASP Principles.md>) |

## Additional Creational Patterns

| Pattern | Summary | Deep Dive |
| --- | --- | --- |
| Simple Factory | Centralize product creation in one class or method. | [Simple Factory Pattern](<./Beyond GoF/Creational/Simple Factory Pattern.md>) |
| Object Pool | Reuse expensive-to-create objects through a pool. | [Object Pool Pattern](<./Beyond GoF/Creational/Object Pool Pattern.md>) |
| Multiton | Manage a fixed set of named singleton instances. | [Read more](<./Beyond GoF/Creational/Multiton Pattern.md>) |
| Lazy Initialization | Delay object or resource creation until first use. | [Read more](<./Beyond GoF/Creational/Lazy Initialization Pattern.md>) |
| Service Locator | Resolve dependencies through a global registry. | [Read more](<./Beyond GoF/Creational/Service Locator Pattern.md>) |
| Dependency Injection | Provide dependencies from the outside. | [Dependency Injection Pattern](<./Beyond GoF/Architectural/Dependency Injection Pattern.md>) |

## Additional Behavioral Patterns

| Pattern | Summary | Deep Dive |
| --- | --- | --- |
| Null Object | Use a no-op object instead of `null`. | [Null Object Pattern](<./Beyond GoF/Behavioral/Null Object Pattern.md>) |
| Specification | Encapsulate business rules and combine them with boolean logic. | [Read more](<./Beyond GoF/Behavioral/Specification Pattern.md>) |
| Special Case | Represent a special situation with a dedicated object. | [Read more](<./Beyond GoF/Behavioral/Special Case Pattern.md>) |
| Context Object | Carry context data through layers without passing many parameters. | [Read more](<./Beyond GoF/Behavioral/Context Object Pattern.md>) |
| Dependency Injection | Make collaborators explicit and interchangeable. | [Dependency Injection Pattern](<./Beyond GoF/Architectural/Dependency Injection Pattern.md>) |

## Architectural Patterns

| Pattern | Summary | Deep Dive |
| --- | --- | --- |
| MVC | Separate Model, View, and Controller. | [MVC Pattern](<./Beyond GoF/Architectural/MVC Pattern.md>) |
| MVP | Passive View coordinated by a Presenter. | [MVP Pattern](<./Beyond GoF/Architectural/MVP Pattern.md>) |
| MVVM | ViewModel with observable state and data binding. | [MVVM Pattern](<./Beyond GoF/Architectural/MVVM Pattern.md>) |
| Dependency Injection | Inject dependencies from a composition root. | [Dependency Injection Pattern](<./Beyond GoF/Architectural/Dependency Injection Pattern.md>) |
| Layered Architecture | Organize code into layers with controlled dependencies. | [Read more](<./Beyond GoF/Architectural/Layered Architecture Pattern.md>) |
| Hexagonal Architecture | Isolate the domain behind ports and adapters. | [Read more](<./Beyond GoF/Architectural/Hexagonal Architecture Pattern.md>) |
| Clean Architecture | Keep business rules independent of frameworks and delivery mechanisms. | [Read more](<./Beyond GoF/Architectural/Clean Architecture Pattern.md>) |
| Event-Driven Architecture | Components communicate through events. | [Read more](<./Beyond GoF/Architectural/Event-Driven Architecture Pattern.md>) |
| Pipe and Filter | Process data through a pipeline of filters. | [Read more](<./Beyond GoF/Architectural/Pipe and Filter Pattern.md>) |
| Microservices | Build systems from independently deployable services. | [Read more](<./Beyond GoF/Architectural/Microservices Pattern.md>) |
| Client-Server | Separate service providers from service consumers. | [Read more](<./Beyond GoF/Architectural/Client-Server Pattern.md>) |
| Broker | Coordinate components through an intermediary broker. | [Read more](<./Beyond GoF/Architectural/Broker Pattern.md>) |
| Blackboard | Collaborate through shared knowledge and specialist agents. | [Read more](<./Beyond GoF/Architectural/Blackboard Pattern.md>) |
| Backends for Frontends | Create client-specific gateways for different frontends. | [Read more](<./Beyond GoF/Architectural/Backends for Frontends Pattern.md>) |

## Enterprise Application Patterns

| Pattern | Summary | Deep Dive |
| --- | --- | --- |
| Repository | Collection-like interface over domain persistence. | [Repository Pattern](<./Beyond GoF/Enterprise/Repository Pattern.md>) |
| Unit of Work | Coordinate transactional changes across objects. | [Unit of Work Pattern](<./Beyond GoF/Enterprise/Unit of Work Pattern.md>) |
| Service Layer | Define application boundaries and use-case orchestration. | [Service Layer Pattern](<./Beyond GoF/Enterprise/Service Layer Pattern.md>) |
| Data Transfer Object | Carry data across layers or processes. | [Data Transfer Object Pattern](<./Beyond GoF/Enterprise/Data Transfer Object Pattern.md>) |
| Data Mapper | Move data between objects and database while keeping them independent. | [Read more](<./Beyond GoF/Enterprise/Data Mapper Pattern.md>) |
| Active Record | Wrap a database row in an object that includes persistence logic. | [Read more](<./Beyond GoF/Enterprise/Active Record Pattern.md>) |
| Identity Map | Ensure each object is loaded only once per transaction. | [Read more](<./Beyond GoF/Enterprise/Identity Map Pattern.md>) |
| Lazy Load | Load related data only when accessed. | [Read more](<./Beyond GoF/Enterprise/Lazy Load Pattern.md>) |
| Gateway | Encapsulate access to an external system or resource. | [Read more](<./Beyond GoF/Enterprise/Gateway Pattern.md>) |
| Value Object | Immutable object defined by its values, not identity. | [Read more](<./Beyond GoF/Enterprise/Value Object Pattern.md>) |
| Query Object | Represent a database query as an object. | [Read more](<./Beyond GoF/Enterprise/Query Object Pattern.md>) |
| Transaction Script | Organize business logic as one procedure per transaction. | [Read more](<./Beyond GoF/Enterprise/Transaction Script Pattern.md>) |
| Table Data Gateway | One gateway object per database table. | [Read more](<./Beyond GoF/Enterprise/Table Data Gateway Pattern.md>) |
| Row Data Gateway | One gateway object per database row. | [Read more](<./Beyond GoF/Enterprise/Row Data Gateway Pattern.md>) |
| Domain Model | Model business concepts as objects with behavior. | [Read more](<./Beyond GoF/Enterprise/Domain Model Pattern.md>) |

## Resilience and Cloud Patterns

| Pattern | Summary | Deep Dive |
| --- | --- | --- |
| Circuit Breaker | Fail fast when a dependency is unhealthy. | [Circuit Breaker Pattern](<./Beyond GoF/Resilience/Circuit Breaker Pattern.md>) |
| Retry | Retry transient failures with bounded attempts and backoff. | [Retry Pattern](<./Beyond GoF/Resilience/Retry Pattern.md>) |
| Bulkhead | Isolate resources so one failure does not exhaust everything. | [Bulkhead Pattern](<./Beyond GoF/Resilience/Bulkhead Pattern.md>) |
| Timeout | Bound how long a call may wait. | [Read more](<./Beyond GoF/Resilience/Timeout Pattern.md>) |
| Rate Limiter | Limit request rate to protect a service. | [Read more](<./Beyond GoF/Resilience/Rate Limiter Pattern.md>) |
| Throttling | Control resource consumption under load. | [Read more](<./Beyond GoF/Resilience/Throttling Pattern.md>) |
| Fallback | Provide an alternative result when a call fails. | [Read more](<./Beyond GoF/Resilience/Fallback Pattern.md>) |
| Cache-Aside | Load data into a cache on demand. | [Read more](<./Beyond GoF/Resilience/Cache-Aside Pattern.md>) |
| Sidecar | Deploy helper functionality alongside a service instance. | [Read more](<./Beyond GoF/Resilience/Sidecar Pattern.md>) |
| Ambassador | Proxy network calls from a service to external dependencies. | [Read more](<./Beyond GoF/Resilience/Ambassador Pattern.md>) |
| Strangler Fig | Migrate a legacy system incrementally. | [Read more](<./Beyond GoF/Resilience/Strangler Fig Pattern.md>) |
| Service Registry | Track available service instances for discovery. | [Read more](<./Beyond GoF/Resilience/Service Registry Pattern.md>) |
| Queue-Based Load Leveling | Use a queue to smooth demand spikes. | [Read more](<./Beyond GoF/Resilience/Queue-Based Load Leveling Pattern.md>) |
| Compensating Transaction | Undo completed steps when a later step fails. | [Read more](<./Beyond GoF/Resilience/Compensating Transaction Pattern.md>) |
| Outbox Pattern | Reliably publish events as part of a database transaction. | [Read more](<./Beyond GoF/Resilience/Outbox Pattern.md>) |

## Distributed and Microservices Patterns

| Pattern | Summary | Deep Dive |
| --- | --- | --- |
| Saga | Coordinate distributed transactions with compensations. | [Saga Pattern](<./Beyond GoF/Distributed/Saga Pattern.md>) |
| CQRS | Separate command and query models. | [CQRS Pattern](<./Beyond GoF/Distributed/CQRS Pattern.md>) |
| Event Sourcing | Persist state as a sequence of events. | [Event Sourcing Pattern](<./Beyond GoF/Distributed/Event Sourcing Pattern.md>) |
| API Gateway | Single entry point for multiple services. | [API Gateway Pattern](<./Beyond GoF/Distributed/API Gateway Pattern.md>) |
| Database per Service | Each microservice owns its data. | [Read more](<./Beyond GoF/Distributed/Database per Service Pattern.md>) |
| Event Bus | Publish and subscribe to events across services. | [Read more](<./Beyond GoF/Distributed/Event Bus Pattern.md>) |
| Process Manager | Coordinate long-running business processes. | [Read more](<./Beyond GoF/Distributed/Process Manager Pattern.md>) |
| Idempotent Consumer | Safely process duplicate messages. | [Read more](<./Beyond GoF/Distributed/Idempotent Consumer Pattern.md>) |
| Distributed Lock | Coordinate exclusive access across processes. | [Read more](<./Beyond GoF/Distributed/Distributed Lock Pattern.md>) |
| Leader Election | Choose one coordinator among replicas. | [Read more](<./Beyond GoF/Distributed/Leader Election Pattern.md>) |

## Concurrency Patterns

| Pattern | Summary | Deep Dive |
| --- | --- | --- |
| Thread Pool | Reuse a fixed set of worker threads. | [Thread Pool Pattern](<./Beyond GoF/Concurrency/Thread Pool Pattern.md>) |
| Producer-Consumer | Decouple producers and consumers with a queue. | [Producer-Consumer Pattern](<./Beyond GoF/Concurrency/Producer-Consumer Pattern.md>) |
| Read-Write Lock | Allow concurrent reads with exclusive writes. | [Read-Write Lock Pattern](<./Beyond GoF/Concurrency/Read-Write Lock Pattern.md>) |
| Active Object | Execute method calls asynchronously in a dedicated thread. | [Read more](<./Beyond GoF/Concurrency/Active Object Pattern.md>) |
| Monitor Object | Synchronize method execution with a mutex and condition variables. | [Read more](<./Beyond GoF/Concurrency/Monitor Object Pattern.md>) |
| Balking | Skip work when an object is not in the right state. | [Read more](<./Beyond GoF/Concurrency/Balking Pattern.md>) |
| Guarded Suspension | Wait until a condition is true. | [Read more](<./Beyond GoF/Concurrency/Guarded Suspension Pattern.md>) |
| Reactor | Dispatch events to handlers using an event loop. | [Read more](<./Beyond GoF/Concurrency/Reactor Pattern.md>) |
| Proactor | Handle asynchronous I/O completions. | [Read more](<./Beyond GoF/Concurrency/Proactor Pattern.md>) |
| Half-Sync/Half-Async | Separate synchronous and asynchronous processing layers. | [Read more](<./Beyond GoF/Concurrency/Half-Sync-Half-Async Pattern.md>) |
| Leader/Follower | Share event handling among thread roles. | [Read more](<./Beyond GoF/Concurrency/Leader-Follower Pattern.md>) |
| Scheduler | Control when threads execute tasks. | [Read more](<./Beyond GoF/Concurrency/Scheduler Pattern.md>) |
| Thread-Specific Storage | Give each thread its own copy of data. | [Read more](<./Beyond GoF/Concurrency/Thread-Specific Storage Pattern.md>) |

## Enterprise Integration Patterns

These patterns are commonly associated with message-based integration systems.

| Pattern | Summary | Deep Dive |
| --- | --- | --- |
| Message Channel | Connect applications through a message channel. | [Read more](<./Beyond GoF/Integration/Message Channel Pattern.md>) |
| Message Router | Route a message to different channels based on rules. | [Read more](<./Beyond GoF/Integration/Message Router Pattern.md>) |
| Message Translator | Translate messages between formats. | [Read more](<./Beyond GoF/Integration/Message Translator Pattern.md>) |
| Content Enricher | Add missing data to a message. | [Read more](<./Beyond GoF/Integration/Content Enricher Pattern.md>) |
| Content Filter | Remove unwanted fields from a message. | [Read more](<./Beyond GoF/Integration/Content Filter Pattern.md>) |
| Splitter | Break one message into multiple messages. | [Read more](<./Beyond GoF/Integration/Splitter Pattern.md>) |
| Aggregator | Combine multiple messages into one. | [Read more](<./Beyond GoF/Integration/Aggregator Pattern.md>) |
| Resequencer | Reorder messages into a meaningful sequence. | [Read more](<./Beyond GoF/Integration/Resequencer Pattern.md>) |
| Pipes and Filters | Process messages through a chain of filters. | [Read more](<./Beyond GoF/Architectural/Pipe and Filter Pattern.md>) |
| Process Manager | Coordinate a multi-step message flow. | [Read more](<./Beyond GoF/Distributed/Process Manager Pattern.md>) |
| Dead Letter Channel | Store messages that cannot be delivered. | [Read more](<./Beyond GoF/Integration/Dead Letter Channel Pattern.md>) |
| Competing Consumers | Process messages concurrently with multiple consumers. | [Read more](<./Beyond GoF/Integration/Competing Consumers Pattern.md>) |

## Functional and Other Patterns

| Pattern | Summary | Deep Dive |
| --- | --- | --- |
| Maybe / Option | Represent a value that may be absent. | [Read more](<./Beyond GoF/Functional/Maybe Option Pattern.md>) |
| Either / Result | Represent success or failure without exceptions. | [Read more](<./Beyond GoF/Functional/Either Result Pattern.md>) |
| Monad | Chain computations while handling context. | [Read more](<./Beyond GoF/Functional/Monad Pattern.md>) |
| Functor | Map over a wrapped value. | [Read more](<./Beyond GoF/Functional/Functor Pattern.md>) |
| Lens | Focus on and update nested immutable data. | [Read more](<./Beyond GoF/Functional/Lens Pattern.md>) |
| Pipeline / Chain | Compose transformations as a sequence of operations. | [Read more](<./Beyond GoF/Functional/Pipeline Pattern.md>) |

## Choosing an Additional Pattern

```mermaid
flowchart TD
    A["What problem are you solving?"] --> B{"Assigning responsibilities to classes?"}
    B -->|Yes| G["GRASP"]
    B -->|No| C{"Separating UI and business logic?"}
    C -->|Yes| UI["MVC / MVP / MVVM"]
    C -->|No| D{"Accessing persistence?"}
    D -->|Yes| E["Repository / Unit of Work / Service Layer / DTO"]
    D -->|No| E2{"Resilience and cloud?"}
    E2 -->|Yes| R["Circuit Breaker / Retry / Bulkhead / Timeout"]
    E2 -->|No| F{"Distributed transactions or scaling reads/writes?"}
    F -->|Yes| DS["Saga / CQRS / Event Sourcing / API Gateway"]
    F -->|No| G2{"Concurrency and threads?"}
    G2 -->|Yes| CO["Thread Pool / Producer-Consumer / Read-Write Lock"]
    G2 -->|No| I["Integration or functional patterns"]
```

## Related Reading

- [README](<./README.md>)
- [SOLID Principles](<./Hallmarks of Good Architecture.md>)
- [UML Diagrams](<./UML Diagrams.md>)
- *Design Patterns: Elements of Reusable Object-Oriented Software* — Gamma, Helm, Johnson, Vlissides (GoF).
- *Applying UML and Patterns* — Craig Larman (GRASP).
- *Patterns of Enterprise Application Architecture* — Martin Fowler.
- *Enterprise Integration Patterns* — Hohpe and Woolf.
- *Cloud Design Patterns* — Microsoft Azure Architecture Center.
