# MVP (Model-View-Presenter) Pattern

> This pattern is an architectural pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Separate presentation logic from the view by introducing a **Presenter** that coordinates the Model and the passive View.

## Problem

In classic MVC, the view often knows about the model and may contain presentation logic. This makes the view harder to test and tightly couples UI code with the application. In MVP, the View becomes a passive interface that only displays data and forwards user events to the Presenter.

## When to Use

- When you want a highly testable UI layer.
- When the view is an interface that can be faked in tests.
- When the view should contain no business or presentation logic.
- When UI frameworks make two-way data binding difficult or undesirable.

## When Not to Use

- When the UI is simple and a Presenter adds unnecessary ceremony.
- When the framework already provides a robust MVC or MVVM architecture.
- When the team would duplicate logic between Presenter and View.

## Pros

1. Views are passive and easy to replace.
2. Presentation logic can be unit tested without a UI.
3. Clear separation between UI and business logic.
4. Works well with both desktop and web UI frameworks.

## Cons

1. Requires more interfaces and classes.
2. The Presenter can become large if many view interactions are added.
3. Each View usually needs a corresponding Presenter interface.

## Structure

```mermaid
classDiagram
    class User {
        -String name
        +getName() String
        +setName(String name) void
    }
    class UserView {
        <<interface>>
        +readName() String
        +displayGreeting(String message) void
    }
    class UserPresenter {
        -User model
        -UserView view
        +saveName() void
    }
    class ConsoleUserView {
        +readName() String
        +displayGreeting(String message) void
    }
    class Client
    UserPresenter --> User : updates
    UserPresenter --> UserView : updates
    UserView <|.. ConsoleUserView
    Client --> UserPresenter : triggers action
```

```mermaid
sequenceDiagram
    participant User as Client
    participant View as UserView
    participant Presenter as UserPresenter
    participant Model as User
    User->>View: enter name
    View->>Presenter: saveName()
    Presenter->>View: readName()
    View-->>Presenter: "Alice"
    Presenter->>Model: setName("Alice")
    Presenter->>View: displayGreeting("Hello, Alice")
    View-->>User: show greeting
```

## Code Example (Java)

### Model

```java
public class User {
    private String name;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
```

### View Contract and Implementation

```java
public interface UserView {
    String readName();
    void displayGreeting(String message);
}

public class ConsoleUserView implements UserView {
    @Override
    public String readName() {
        return "Alice"; // Demo input; in a real app read from a text field or console.
    }

    @Override
    public void displayGreeting(String message) {
        System.out.println(message);
    }
}
```

### Presenter

```java
public class UserPresenter {
    private final User model;
    private final UserView view;

    public UserPresenter(User model, UserView view) {
        this.model = model;
        this.view = view;
    }

    public void saveName() {
        String name = view.readName();
        model.setName(name);
        view.displayGreeting("Hello, " + model.getName());
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        User model = new User();
        UserView view = new ConsoleUserView();
        UserPresenter presenter = new UserPresenter(model, view);

        presenter.saveName();
    }
}
```

## Related Patterns

- **MVC** lets the controller coordinate the model and view; MVP makes the view more passive and puts presentation logic in the Presenter.
- **MVVM** uses a ViewModel with data binding instead of manual View-Presenter calls.
- **Observer** can notify the Presenter when view events occur.
- **Command** can represent user actions triggered from the View.
- **Mediator** centralizes communication between UI components.
