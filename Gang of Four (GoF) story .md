# Gang of Four (GoF)

## Who are the "Gang of Four"?

They are the authors of one of the most influential books on software design: *Design Patterns: Elements of Reusable Object-Oriented Software* (1994).

The Gang of Four (GoF) are:

- Erich Gamma
- Richard Helm
- Ralph Johnson
- John Vlissides

```mermaid
timeline
    title Gang of Four Timeline
    1994 : Design Patterns book published
    1994 : 23 patterns standardized
    1995 : GoF patterns become a shared vocabulary
    Today : Patterns remain a foundation of OOP design
```

## Why They Matter

Before this book, developers re-invented solutions repeatedly and had no common vocabulary.

The GoF:

- Standardized 23 core design patterns.
- Gave them names such as **Builder**, **Factory Method**, **Singleton**, and **Observer**.
- Grouped the patterns into three categories: Creational, Structural, and Behavioral.
- Created a shared language for discussing object-oriented design.

## The 23 GoF Patterns

```mermaid
flowchart TD
    GoF["Gang of Four Patterns"] --> C["Creational (5)"]
    GoF --> S["Structural (7)"]
    GoF --> B["Behavioral (11)"]
    C --> C1["Singleton"]
    C --> C2["Factory Method"]
    C --> C3["Abstract Factory"]
    C --> C4["Builder"]
    C --> C5["Prototype"]
    S --> S1["Adapter"]
    S --> S2["Bridge"]
    S --> S3["Composite"]
    S --> S4["Decorator"]
    S --> S5["Facade"]
    S --> S6["Flyweight"]
    S --> S7["Proxy"]
    B --> B1["Chain of Responsibility"]
    B --> B2["Command"]
    B --> B3["Interpreter"]
    B --> B4["Iterator"]
    B --> B5["Mediator"]
    B --> B6["Memento"]
    B --> B7["Observer"]
    B --> B8["State"]
    B --> B9["Strategy"]
    B --> B10["Template Method"]
    B --> B11["Visitor"]
```

### 1. Creational Patterns

Creational patterns focus on how objects are created.

- [Singleton](<./Creational/Singleton Pattern.md>) — one shared instance.
- [Factory Method](<./Creational/Factory Method Pattern.md>) — subclasses choose the concrete product.
- [Abstract Factory](<./Creational/Abstract Factory Pattern.md>) — families of related products.
- [Builder](<./Creational/Builder Pattern.md>) — construct complex objects step by step.
- [Prototype](<./Creational/Prototype Pattern.md>) — create objects by cloning.

### 2. Structural Patterns

Structural patterns focus on how classes and objects are composed.

- [Adapter](<./Structural/Adapter Pattern.md>) — make incompatible interfaces work together.
- [Bridge](<./Structural/Bridge Pattern.md>) — separate abstraction from implementation.
- [Composite](<./Structural/Composite Pattern.md>) — treat leaves and groups uniformly.
- [Decorator](<./Structural/Decorator Pattern.md>) — add responsibilities dynamically.
- [Facade](<./Structural/Facade Pattern.md>) — simplify access to a subsystem.
- [Flyweight](<./Structural/Flyweight Pattern.md>) — share common state.
- [Proxy](<./Structural/Proxy Pattern.md>) — control access to another object.

### 3. Behavioral Patterns

Behavioral patterns focus on communication and the assignment of responsibilities between objects.

- [Chain of Responsibility](<./Behavioral/Chain of Responsibility Pattern.md>) — pass a request along a chain of handlers.
- [Command](<./Behavioral/Command Pattern.md>) — encapsulate a request as an object.
- [Interpreter](<./Behavioral/Interpreter Pattern.md>) — interpret a small grammar.
- [Iterator](<./Behavioral/Iterator Pattern.md>) — traverse a collection without exposing its structure.
- [Mediator](<./Behavioral/Mediator Pattern.md>) — centralize communication between objects.
- [Memento](<./Behavioral/Memento Pattern.md>) — save and restore state.
- [Observer](<./Behavioral/Observer Pattern.md>) — notify subscribers when state changes.
- [State](<./Behavioral/State Pattern.md>) — change behavior when internal state changes.
- [Strategy](<./Behavioral/Strategy Pattern.md>) — select interchangeable algorithms.
- [Template Method](<./Behavioral/Template Method Pattern.md>) — define an algorithm skeleton.
- [Visitor](<./Behavioral/Visitor Pattern.md>) — add operations without changing element classes.

## Simple Mental Model

```mermaid
flowchart LR
    A["Need flexible object creation"] --> B["Builder"]
    C["Need interchangeable behavior"] --> D["Strategy"]
    E["Need decoupled communication"] --> F["Observer"]
    G["Need a simplified API"] --> H["Facade"]
    I["Need to control access"] --> J["Proxy"]
    K["Need to share memory-heavy state"] --> L["Flyweight"]
    M["Need a tree of objects"] --> N["Composite"]
    O["Need to undo changes"] --> P["Memento"]
```

| Need | Pattern |
| --- | --- |
| One shared instance | Singleton |
| Flexible object creation | Builder / Factory Method / Abstract Factory |
| Create by copying | Prototype |
| Interchangeable behavior | Strategy / State |
| Decoupled communication | Observer / Mediator |
| Simplified API | Facade |
| Controlled access | Proxy |
| Reuse common state | Flyweight |
| Tree structures | Composite / Decorator |
| Undo / restore | Memento / Command |

## Related Reading

- [Creational Design Patterns](<./Creational Design Patterns.md>)
- [Structural Design Patterns](<./Structural Design Patterns.md>)
- [Behavioral Design Patterns](<./Behavioral Design Patterns.md>)
- [Beyond GoF Design Patterns](<./Beyond GoF Design Patterns.md>)
- [UML Diagrams](<./UML Diagrams.md>)
