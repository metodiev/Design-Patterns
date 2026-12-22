# Behavioral Design Patterns

Behavioral Design Patterns are design patterns that improve interaction and communication between objects.
These patterns offer loosely coupled ways of allowing objects to "talk" to each other and exchange messages.

```mermaid
flowchart TD
    B["Behavioral Design Patterns"] --> C["Communication"]
    B --> S["State and behavior"]
    B --> T["Traversal and history"]
    C --> CoR["Chain of Responsibility"]
    C --> Cmd["Command"]
    C --> Med["Mediator"]
    C --> Obs["Observer"]
    S --> St["State"]
    S --> Str["Strategy"]
    S --> TM["Template Method"]
    S --> V["Visitor"]
    S --> Int["Interpreter"]
    T --> It["Iterator"]
    T --> Mem["Memento"]
```

## Patterns

| Pattern | Intent |
| --- | --- |
| [Chain of Responsibility Pattern](<./Behavioral/Chain of Responsibility Pattern.md>) | Pass a request along a chain of handlers until one handles it. |
| [Command Pattern](<./Behavioral/Command Pattern.md>) | Encapsulate a request as an object. |
| [Interpreter Pattern](<./Behavioral/Interpreter Pattern.md>) | Represent and evaluate a small grammar as an expression tree. |
| [Iterator Pattern](<./Behavioral/Iterator Pattern.md>) | Traverse a collection without exposing its representation. |
| [Mediator Pattern](<./Behavioral/Mediator Pattern.md>) | Centralize communication between objects. |
| [Memento Pattern](<./Behavioral/Memento Pattern.md>) | Save and restore an object's state without breaking encapsulation. |
| [Observer Pattern](<./Behavioral/Observer Pattern.md>) | Notify subscribers automatically when a publisher changes state. |
| [State Pattern](<./Behavioral/State Pattern.md>) | Change behavior when an object's internal state changes. |
| [Strategy Pattern](<./Behavioral/Strategy Pattern.md>) | Select an interchangeable algorithm at runtime. |
| [Template Method Pattern](<./Behavioral/Template Method Pattern.md>) | Define an algorithm skeleton and defer steps to subclasses. |
| [Visitor Pattern](<./Behavioral/Visitor Pattern.md>) | Perform operations on an object structure without changing its classes. |

## Choosing a Behavioral Pattern

```mermaid
flowchart TD
    A["Need a behavioral design"] --> B{"One object changes state and many depend on it?"}
    B -->|Yes| Obs["Observer"]
    B -->|No| C{"Need to swap algorithms at runtime?"}
    C -->|Yes| Str["Strategy"]
    C -->|No| D{"Behavior depends on internal state?"}
    D -->|Yes| St["State"]
    D -->|No| E{"Need undo, queueing, or logging of requests?"}
    E -->|Yes| Cmd["Command"]
    E -->|No| F{"Need to traverse a collection?"}
    F -->|Yes| It["Iterator"]
    F -->|No| G{"Need to simplify many-to-many communication?"}
    G -->|Yes| Med["Mediator"]
    G -->|No| H{"Need to restore a previous state?"}
    H -->|Yes| Mem["Memento"]
    H -->|No| I{"Need to vary steps of a fixed algorithm?"}
    I -->|Yes| TM["Template Method"]
    I -->|No| J{"Need to add operations over an object structure?"}
    J -->|Yes| V["Visitor"]
    J -->|No| K{"Need to handle a request through a chain of handlers?"}
    K -->|Yes| CoR["Chain of Responsibility"]
    K -->|No| Int["Interpreter"]
```
