# Structural Design Patterns

Structural Design Patterns are design patterns that improve and simplify your designs by identifying the most efficient and reusable way to compose relationships among entities.
This allows for the best and most efficient ways of creating complex hierarchies of objects.

```mermaid
flowchart TD
    S["Structural Design Patterns"] --> A["Adapter"]
    S --> B["Bridge"]
    S --> C["Composite"]
    S --> D["Decorator"]
    S --> F["Facade"]
    S --> FW["Flyweight"]
    S --> P["Proxy"]
    A --> A1["Make incompatible interfaces work together"]
    B --> B1["Separate abstraction from implementation"]
    C --> C1["Treat leaves and groups uniformly"]
    D --> D1["Add responsibilities dynamically"]
    F --> F1["Simplify access to a subsystem"]
    FW --> FW1["Share common state to save memory"]
    P --> P1["Control access to an object"]
```

## Patterns

| Pattern | Intent |
| --- | --- |
| [Adapter Pattern](<./Structural/Adapter Pattern.md>) | Convert one interface into another interface expected by the client. |
| [Bridge Pattern](<./Structural/Bridge Pattern.md>) | Decouple an abstraction from its implementation so both can vary independently. |
| [Composite Pattern](<./Structural/Composite Pattern.md>) | Compose objects into trees and treat leaves and composites uniformly. |
| [Decorator Pattern](<./Structural/Decorator Pattern.md>) | Attach additional responsibilities to an object dynamically. |
| [Facade Pattern](<./Structural/Facade Pattern.md>) | Provide a simplified interface to a complex subsystem. |
| [Flyweight Pattern](<./Structural/Flyweight Pattern.md>) | Share fine-grained objects to reduce memory usage. |
| [Proxy Pattern](<./Structural/Proxy Pattern.md>) | Provide a placeholder to control access to another object. |

## Choosing a Structural Pattern

```mermaid
flowchart TD
    A["Need a structural design"] --> B{"Incompatible interfaces?"}
    B -->|Yes| Ad["Adapter"]
    B -->|No| C{"Need to add responsibilities to an object?"}
    C -->|Yes| De["Decorator"]
    C -->|No| D{"Need to control access to an object?"}
    D -->|Yes| Pr["Proxy"]
    D -->|No| E{"Need to simplify a complex subsystem?"}
    E -->|Yes| Fa["Facade"]
    E -->|No| F{"Need a tree of objects?"}
    F -->|Yes| Co["Composite"]
    F -->|No| G{"Many similar objects using too much memory?"}
    G -->|Yes| Fl["Flyweight"]
    G -->|No| Br["Bridge"]
```
