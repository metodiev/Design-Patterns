# UML Diagrams

UML (Unified Modeling Language) diagrams help communicate software design. The diagrams in this repository are written in [Mermaid](https://mermaid.js.org/), which renders directly in GitHub, VS Code, and many Markdown viewers.

## Class Diagrams

Class diagrams show classes, interfaces, their members, and the relationships between them.

```mermaid
classDiagram
    class Order {
        -String id
        +getTotal() double
        +addItem(OrderItem item) void
    }
    class OrderItem {
        -String productId
        -int quantity
        -double price
    }
    class PaymentMethod {
        <<interface>>
        +pay(double amount) void
    }
    class CardPayment {
        +pay(double amount) void
    }
    class PayPalPayment {
        +pay(double amount) void
    }
    Order *-- OrderItem : contains
    Order --> PaymentMethod : uses
    PaymentMethod <|.. CardPayment
    PaymentMethod <|.. PayPalPayment
```

### Visibility

| Symbol | Meaning |
| --- | --- |
| `+` | Public |
| `-` | Private |
| `#` | Protected |
| `~` | Package / internal |

### Relationships

| Mermaid syntax | UML relationship | Meaning |
| --- | --- | --- |
| `<\|--` | Inheritance | A subclass extends a superclass. |
| `<\|..` | Realization | A class implements an interface. |
| `*--` | Composition | An owning whole contains parts that cannot outlive it. |
| `o--` | Aggregation | A whole contains parts that can exist independently. |
| `-->` | Association | A class knows about and uses another class. |
| `..>` | Dependency | A class temporarily depends on another class. |

```mermaid
classDiagram
    class A
    class B
    class C
    class D
    class E
    class F
    A <|-- B : inheritance
    C <|.. D : realization
    E *-- F : composition
    E o-- F : aggregation
    E --> F : association
    E ..> F : dependency
```

### Abstract and Interface Notation

```mermaid
classDiagram
    class Shape {
        <<abstract>>
        +area() double
    }
    class Printable {
        <<interface>>
        +print() void
    }
    class Circle {
        -double radius
        +area() double
        +print() void
    }
    Shape <|-- Circle
    Printable <|.. Circle
```

## Sequence Diagrams

Sequence diagrams show how objects interact over time.

```mermaid
sequenceDiagram
    actor User
    participant UI as CheckoutUI
    participant Service as OrderService
    participant Gateway as PaymentGateway
    User->>UI: placeOrder(cart)
    UI->>Service: checkout(cart)
    Service->>Gateway: charge(total)
    alt payment accepted
        Gateway-->>Service: approved
        Service-->>UI: OrderResult.success()
        UI-->>User: Show confirmation
    else payment declined
        Gateway-->>Service: declined
        Service-->>UI: OrderResult.failure()
        UI-->>User: Show error
    end
```

### Common Sequence Elements

- `participant` — declares an object or role in the interaction.
- `->>` — synchronous call.
- `-->>` — response or return message.
- `alt` / `else` / `end` — conditional interaction.
- `loop` / `end` — repeated interaction.
- `opt` / `end` — optional interaction.
- `Note over A,B: text` — annotation.

```mermaid
sequenceDiagram
    participant Client
    participant Cache
    participant Service
    participant DB
    Client->>Cache: get(key)
    alt cache hit
        Cache-->>Client: cached value
    else cache miss
        Cache-->>Client: null
        Client->>Service: load(key)
        Service->>DB: query(key)
        DB-->>Service: row
        Service-->>Client: value
        Client->>Cache: put(key, value)
    end
```

## State Diagrams

State diagrams describe the states of an object and the events that trigger transitions between them.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Published : publish()
    Published --> Archived : archive()
    Archived --> Draft : restore()
    Archived --> [*]
```

## Activity and Flow Diagrams

Flowcharts are useful for showing algorithms, decision trees, and pattern selection guides.

```mermaid
flowchart TD
    A["Start"] --> B{"Is the cache populated?"}
    B -->|Yes| C["Return cached value"]
    B -->|No| D["Load value from database"]
    D --> E["Store value in cache"]
    E --> C
    C --> F["End"]
```

## Component Diagrams

Component or architecture diagrams show how larger parts of a system fit together.

```mermaid
flowchart LR
    Web["Web UI"] --> API["REST API"]
    API --> Auth["Authentication"]
    API --> Orders["Order Service"]
    API --> Catalog["Catalog Service"]
    Orders --> DB[("Orders DB")]
    Catalog --> DB2[("Catalog DB")]
    Orders --> Queue["Message Queue"]
    Queue --> Notifications["Notification Worker"]
```

## Choosing the Right Diagram

| Pattern type | Recommended diagrams |
| --- | --- |
| Creational patterns | Class diagram, sequence diagram |
| Structural patterns | Class diagram, object/tree diagram |
| Behavioral patterns | Class diagram, sequence diagram, state diagram |
| Algorithms and decisions | Flowchart |
| System architecture | Component/flowchart diagram |

## Tips for Mermaid Diagrams

1. Keep diagrams focused on a single idea.
2. Prefer meaningful names over abbreviated names.
3. Add labels to relationships when the meaning is not obvious.
4. Use `<<interface>>` and `<<abstract>>` annotations in class diagrams.
5. Keep line lengths reasonable and verify that the diagram renders.
6. Use class diagrams for static structure and sequence diagrams for runtime behavior.

## Related Reading

- [Gang of Four (GoF) story](<./Gang of Four (GoF) story .md>)
- [Creational Design Patterns](<./Creational Design Patterns.md>)
- [Structural Design Patterns](<./Structural Design Patterns.md>)
- [Behavioral Design Patterns](<./Behavioral Design Patterns.md>)
