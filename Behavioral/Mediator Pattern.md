# Mediator Pattern

## Intent

Define an object that encapsulates how a set of objects interact. Mediator promotes loose coupling by keeping objects from referring to each other explicitly, and it lets you vary their interaction independently.

## Problem

When many objects communicate directly, the system becomes a mesh of references. Every object must know about many others, changing one component affects others, and reusing a component in another context becomes difficult.

```mermaid
flowchart LR
    subgraph Direct["Direct communication: mesh"]
        A["Colleague A"] <--> B["Colleague B"]
        B <--> C["Colleague C"]
        A <--> C
        A <--> D["Colleague D"]
        B <--> D
        C <--> D
    end
    subgraph Mediated["Mediator: hub"]
        M["Mediator"]
        A2["Colleague A"] --> M
        B2["Colleague B"] --> M
        C2["Colleague C"] --> M
        D2["Colleague D"] --> M
        M --> A2
        M --> B2
        M --> C2
        M --> D2
    end
```

The Mediator pattern replaces many-to-many communication with a central hub. Colleagues no longer communicate directly; they send messages to the mediator, which forwards them.

## When to Use

- When a set of objects communicate in well-defined but complex ways.
- When you want to reuse an object in another context but it depends on many other objects.
- When you want to centralize communication logic that is spread across many classes.
- When you want to change the interaction between components without changing the components themselves.

## When Not to Use

- When the number of colleagues is small and direct references are simple and clear.
- When the mediator would become a god object with too much logic.

## Pros

1. It reduces coupling between colleagues.
2. It centralizes control over how colleagues interact.
3. It simplifies the communication protocol between components.
4. It follows the **Single Responsibility Principle** by moving communication logic into the mediator.
5. It follows the **Open/Closed Principle**: new colleagues only need to know the mediator.

## Cons

1. The mediator can become a god object that is hard to maintain.
2. It can become a performance bottleneck in large systems.
3. It adds an extra layer of indirection.

## Structure

```mermaid
classDiagram
    class Mediator {
        <<interface>>
        +sendMessage(String message, Colleague sender) void
    }
    class ConcreteMediator {
        -List colleagues
        +addColleague(Colleague colleague) void
        +sendMessage(String message, Colleague sender) void
    }
    class Colleague {
        <<abstract>>
        -Mediator mediator
        -String name
        +send(String message) void
        +receive(String message) void
    }
    class ConcreteColleagueA {
        +send(String message) void
        +receive(String message) void
    }
    class ConcreteColleagueB {
        +send(String message) void
        +receive(String message) void
    }
    Mediator <|.. ConcreteMediator
    Colleague <|-- ConcreteColleagueA
    Colleague <|-- ConcreteColleagueB
    Colleague --> Mediator : communicates through
    ConcreteMediator --> Colleague : routes messages
```

```mermaid
sequenceDiagram
    participant Alice as User Alice
    participant Room as ChatRoom
    participant Bob as User Bob
    participant Carol as User Carol
    Alice->>Room: sendMessage("Hello", Alice)
    Room->>Bob: receive("Alice: Hello")
    Room->>Carol: receive("Alice: Hello")
    Room-->>Alice: message delivered
```

## Design Considerations

1. Define a `Mediator` interface that colleagues use to communicate.
2. Create a `ConcreteMediator` that knows all colleagues and coordinates their interaction.
3. Create a `Colleague` base class that holds a reference to the mediator.
4. Keep colleagues unaware of each other; they should only know the mediator.
5. Be careful with the mediator's size. If it grows too large, split it into smaller mediators or move logic back to colleagues.
6. Decide whether communication is broadcast or selective.

## Code Example (Java)

### Mediator Interface

```java
public interface ChatMediator {
    void addUser(User user);
    void sendMessage(String message, User sender);
}
```

### Concrete Mediator

```java
import java.util.ArrayList;
import java.util.List;

public class ChatRoom implements ChatMediator {
    private final List<User> users = new ArrayList<>();

    @Override
    public void addUser(User user) {
        users.add(user);
    }

    @Override
    public void sendMessage(String message, User sender) {
        for (User user : users) {
            if (user != sender) {
                user.receive(sender.getName() + ": " + message);
            }
        }
    }
}
```

### Colleague Classes

```java
public abstract class User {
    protected final ChatMediator mediator;
    protected final String name;

    protected User(ChatMediator mediator, String name) {
        this.mediator = mediator;
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public abstract void send(String message);

    public abstract void receive(String message);
}

public class ChatUser extends User {
    public ChatUser(ChatMediator mediator, String name) {
        super(mediator, name);
    }

    @Override
    public void send(String message) {
        mediator.sendMessage(message, this);
    }

    @Override
    public void receive(String message) {
        System.out.println(name + " received: " + message);
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        ChatMediator room = new ChatRoom();

        User alice = new ChatUser(room, "Alice");
        User bob = new ChatUser(room, "Bob");
        User carol = new ChatUser(room, "Carol");

        room.addUser(alice);
        room.addUser(bob);
        room.addUser(carol);

        alice.send("Hello everyone!");
    }
}
```

```mermaid
classDiagram
    class ChatMediator {
        <<interface>>
        +addUser(User user) void
        +sendMessage(String message, User sender) void
    }
    class ChatRoom {
        -List users
        +addUser(User user) void
        +sendMessage(String message, User sender) void
    }
    class User {
        <<abstract>>
        -ChatMediator mediator
        -String name
        +send(String message) void
        +receive(String message) void
    }
    class ChatUser {
        +send(String message) void
        +receive(String message) void
    }
    ChatMediator <|.. ChatRoom
    User <|-- ChatUser
    User --> ChatMediator : uses
    ChatRoom --> User : routes messages to
```

## Related Patterns

- **Observer** distributes notifications from a publisher to subscribers; Mediator centralizes and coordinates communication among colleagues.
- **Facade** simplifies access to a subsystem; Mediator manages interaction between peers.
- **Chain of Responsibility** passes a request along a chain of handlers; Mediator routes messages among colleagues.
- **Command** can be used to represent requests passed through a Mediator.
