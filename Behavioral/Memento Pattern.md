# Memento Pattern

## Intent

Without violating encapsulation, capture and externalize an object's internal state so that the object can be restored to this state later.

## Problem

You need to implement undo, rollback, or history for an object. If you simply expose the object's fields so that another class can save and restore them, you break encapsulation. If you store snapshots inside the object itself, the object takes on another responsibility.

The Memento pattern solves this by letting the object (the Originator) create a snapshot object (the Memento) that stores its state privately. A Caretaker keeps the mementos and can restore the originator later without inspecting the snapshot's contents.

## When to Use

- When you need to support undo/redo or rollback.
- When you need to save and restore an object's state without breaking encapsulation.
- When you need a history of states for an editor, game, or workflow.
- When direct access to an object's state would expose implementation details.

## When Not to Use

- When saving state is expensive or memory-heavy and history is not really needed.
- When the originator has a simple state that the client can already manage.
- When snapshots would be very large or created very frequently.

## Pros

1. You can save and restore state without exposing internal details.
2. It preserves encapsulation and supports the **Single Responsibility Principle**.
3. You can maintain a history of states easily.
4. The originator does not need to know how snapshots are stored.

## Cons

1. Every snapshot consumes memory, which can be significant for frequent snapshots or large states.
2. Creating snapshots frequently can affect performance.
3. Caretakers must manage the lifecycle of mementos and avoid leaking them.

## Structure

```mermaid
classDiagram
    class Originator {
        -String state
        +setState(String state) void
        +getState() String
        +createMemento() Memento
        +restore(Memento memento) void
    }
    class Memento {
        -String state
        +Memento(String state)
        +getState() String
    }
    class Caretaker {
        -List mementos
        +save(Originator originator) void
        +undo(Originator originator) void
    }
    Originator ..> Memento : creates
    Caretaker --> Memento : stores
    Caretaker --> Originator : restores
```

```mermaid
sequenceDiagram
    participant Client
    participant Editor as Originator
    participant History as Caretaker
    Client->>Editor: setText("version 1")
    Client->>History: save(editor)
    History->>Editor: createMemento()
    Editor-->>History: EditorMemento("version 1")
    Client->>Editor: setText("version 2")
    Client->>History: undo(editor)
    History->>Editor: restore(EditorMemento("version 1"))
    Editor-->>Client: text restored to "version 1"
```

## Design Considerations

1. Identify the originator whose state must be saved and restored.
2. Create an immutable `Memento` class that stores the snapshot.
3. The originator creates and restores mementos; it should not expose mutable internal collections directly.
4. Create a `Caretaker` that stores mementos and manages history.
5. Consider limiting the number of stored mementos to avoid unbounded memory growth.
6. If possible, make the memento immutable and do not let the caretaker inspect its contents.

## Code Example (Java)

### Memento

```java
public final class EditorMemento {
    private final String text;

    public EditorMemento(String text) {
        this.text = text;
    }

    String getText() {
        return text;
    }
}
```

### Originator

```java
public class Editor {
    private String text = "";

    public void setText(String text) {
        this.text = text;
    }

    public String getText() {
        return text;
    }

    public EditorMemento createMemento() {
        return new EditorMemento(text);
    }

    public void restore(EditorMemento memento) {
        this.text = memento.getText();
    }
}
```

### Caretaker

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class History {
    private final Deque<EditorMemento> mementos = new ArrayDeque<>();

    public void save(Editor editor) {
        mementos.push(editor.createMemento());
    }

    public void undo(Editor editor) {
        if (mementos.isEmpty()) {
            System.out.println("Nothing to undo");
            return;
        }
        editor.restore(mementos.pop());
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Editor editor = new Editor();
        History history = new History();

        editor.setText("Version 1");
        history.save(editor);

        editor.setText("Version 2");
        history.save(editor);

        editor.setText("Version 3");

        history.undo(editor);
        System.out.println(editor.getText()); // Version 2

        history.undo(editor);
        System.out.println(editor.getText()); // Version 1
    }
}
```

```mermaid
classDiagram
    class Editor {
        -String text
        +setText(String text) void
        +getText() String
        +createMemento() EditorMemento
        +restore(EditorMemento memento) void
    }
    class EditorMemento {
        -String text
        +EditorMemento(String text)
        +getText() String
    }
    class History {
        -Deque mementos
        +save(Editor editor) void
        +undo(Editor editor) void
    }
    Editor ..> EditorMemento : creates
    History --> EditorMemento : stores
    History --> Editor : restores
```

```mermaid
flowchart LR
    A["Version 1"] --> B["Save snapshot"]
    B --> C["Version 2"]
    C --> D["Save snapshot"]
    D --> E["Version 3"]
    E -->|"undo()"| C
    C -->|"undo()"| A
```

## Related Patterns

- **Command** can use Memento to implement undo for commands.
- **Prototype** copies an object to create new objects; Memento saves state for restoration.
- **State** can use Memento to save an object's state before transitioning.
- **Iterator** can use Memento to store traversal state.
