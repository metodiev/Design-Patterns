# Command Pattern

## Intent

Encapsulate a request as an object, thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations.

## Problem

Suppose you are building a remote control with buttons that operate different devices. The remote should not know the details of how a light, TV, or stereo works. It should only trigger an action.

If the remote calls device methods directly, it becomes tightly coupled to every device, and adding support for new devices requires changing the remote. Undo, queuing, and macros also become hard to implement.

The Command pattern turns a request into a standalone object that contains all the information needed to perform the action. The invoker simply calls `execute()` on the command object.

## When to Use

- When you want to parameterize objects with operations.
- When you want to queue, schedule, or log operations.
- When you need to support undoable operations.
- When you want to decouple an invoker from the receiver.
- When you need to structure a system around high-level operations built on primitive operations (for example, transactions).

## When Not to Use

- When the operation is trivial and has no need for undo, queuing, or decoupling.
- When adding a command class for every small action would create unnecessary boilerplate.

## Pros

1. It decouples the object that invokes the operation from the object that performs it.
2. You can implement undo and redo.
3. You can compose commands into macros.
4. You can queue and schedule commands.
5. It follows the **Open/Closed Principle**: new commands can be added without changing the invoker.
6. It follows the **Single Responsibility Principle**: each command encapsulates one action.

## Cons

1. The number of classes increases because each action becomes a command class.
2. The design can feel over-engineered for simple applications.
3. Undo support requires careful state management in each command.

## Structure

```mermaid
classDiagram
    class Command {
        <<interface>>
        +execute() void
        +undo() void
    }
    class ConcreteCommand {
        -Receiver receiver
        +execute() void
        +undo() void
    }
    class Receiver {
        +action() void
        +reverseAction() void
    }
    class Invoker {
        -Command command
        +setCommand(Command command) void
        +run() void
        +undo() void
    }
    class Client
    Command <|.. ConcreteCommand
    ConcreteCommand --> Receiver : calls
    Invoker --> Command : triggers
    Client ..> ConcreteCommand : creates
    Client --> Invoker : configures
```

```mermaid
sequenceDiagram
    participant Client
    participant Invoker as RemoteControl
    participant Command as LightOnCommand
    participant Receiver as Light
    Client->>Invoker: setCommand(lightOn)
    Client->>Invoker: pressButton()
    Invoker->>Command: execute()
    Command->>Receiver: turnOn()
    Receiver-->>Command: light is on
    Command-->>Invoker: command executed
    Client->>Invoker: undo()
    Invoker->>Command: undo()
    Command->>Receiver: turnOff()
```

## Design Considerations

1. Define a `Command` interface with `execute()` and, if needed, `undo()`.
2. Create concrete commands that hold a reference to the receiver and delegate the work.
3. Create an invoker that stores and triggers commands without knowing their details.
4. The client creates the command, configures it with the receiver, and gives it to the invoker.
5. Decide how to handle command history for undo and redo. A stack of executed commands is a common approach.
6. Keep commands immutable when possible; if a command stores state for undo, make that state explicit.

## Code Example (Java)

### Command Interface

```java
public interface Command {
    void execute();
    void undo();
}
```

### Receiver

```java
public class Light {
    public void turnOn() {
        System.out.println("Light is on");
    }

    public void turnOff() {
        System.out.println("Light is off");
    }
}
```

### Concrete Commands

```java
public class LightOnCommand implements Command {
    private final Light light;

    public LightOnCommand(Light light) {
        this.light = light;
    }

    @Override
    public void execute() {
        light.turnOn();
    }

    @Override
    public void undo() {
        light.turnOff();
    }
}

public class LightOffCommand implements Command {
    private final Light light;

    public LightOffCommand(Light light) {
        this.light = light;
    }

    @Override
    public void execute() {
        light.turnOff();
    }

    @Override
    public void undo() {
        light.turnOn();
    }
}
```

### Invoker

```java
public class RemoteControl {
    private Command command;
    private Command lastCommand;

    public void setCommand(Command command) {
        this.command = command;
    }

    public void pressButton() {
        if (command == null) {
            throw new IllegalStateException("No command set");
        }
        command.execute();
        lastCommand = command;
    }

    public void undo() {
        if (lastCommand != null) {
            lastCommand.undo();
            lastCommand = null;
        }
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Light light = new Light();
        RemoteControl remote = new RemoteControl();

        remote.setCommand(new LightOnCommand(light));
        remote.pressButton();

        remote.undo();

        remote.setCommand(new LightOffCommand(light));
        remote.pressButton();
    }
}
```

```mermaid
classDiagram
    class Command {
        <<interface>>
        +execute() void
        +undo() void
    }
    class LightOnCommand {
        -Light light
        +execute() void
        +undo() void
    }
    class LightOffCommand {
        -Light light
        +execute() void
        +undo() void
    }
    class Light {
        +turnOn() void
        +turnOff() void
    }
    class RemoteControl {
        -Command command
        -Command lastCommand
        +setCommand(Command command) void
        +pressButton() void
        +undo() void
    }
    Command <|.. LightOnCommand
    Command <|.. LightOffCommand
    LightOnCommand --> Light : receiver
    LightOffCommand --> Light : receiver
    RemoteControl --> Command : invokes
```

## Related Patterns

- **Strategy** selects an algorithm; Command encapsulates a request and supports undo, queuing, and invocation.
- **Memento** can be used by commands to save and restore state for undo.
- **Composite** can be used to create macro commands that execute a group of commands.
- **Chain of Responsibility** passes a request along a chain; Command turns a request into an object.
- **Invoker** and **Receiver** are roles rather than separate GoF patterns.
