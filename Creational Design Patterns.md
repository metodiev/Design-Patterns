# Creational Design Patterns

Creational Design Patterns are design patterns that manage object creation mechanisms.
They are designed to create objects in flexible and highly adaptable ways.
These patterns offer the most reusable and flexible ways of creating object instances.

```mermaid
flowchart TD
    C["Creational Design Patterns"] --> S["Singleton"]
    C --> FM["Factory Method"]
    C --> AF["Abstract Factory"]
    C --> B["Builder"]
    C --> P["Prototype"]
    S --> S1["One shared instance"]
    FM --> FM1["Subclasses choose the product"]
    AF --> AF1["Families of related products"]
    B --> B1["Build complex objects step by step"]
    P --> P1["Create objects by cloning"]
```

## Patterns

| Pattern | Intent |
| --- | --- |
| [Singleton Pattern](<./Creational/Singleton Pattern.md>) | Ensure a class has only one instance and provide a global access point. |
| [Factory Method Pattern](<./Creational/Factory Method Pattern.md>) | Define an interface for creating objects, but let subclasses decide which class to instantiate. |
| [Abstract Factory Pattern](<./Creational/Abstract Factory Pattern.md>) | Create families of related objects without specifying concrete classes. |
| [Builder Pattern](<./Creational/Builder Pattern.md>) | Construct complex objects step by step. |
| [Prototype Pattern](<./Creational/Prototype Pattern.md>) | Create new objects by copying an existing prototype. |

## Choosing a Creational Pattern

```mermaid
flowchart TD
    A["Need to create an object"] --> B{"Only one instance needed?"}
    B -->|Yes| S["Singleton"]
    B -->|No| C{"Complex object with many optional parts?"}
    C -->|Yes| Bld["Builder"]
    C -->|No| D{"Create by copying an existing object?"}
    D -->|Yes| P["Prototype"]
    D -->|No| E{"Need a family of related products?"}
    E -->|Yes| AF["Abstract Factory"]
    E -->|No| FM["Factory Method"]
```
