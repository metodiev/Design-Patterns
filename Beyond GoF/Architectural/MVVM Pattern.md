# MVVM (Model-View-ViewModel) Pattern

> This pattern is an architectural pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Separate the user interface from business logic by introducing a **ViewModel** that exposes state and commands to the View, typically through data binding.

The ViewModel is an abstraction of the View: it holds presentation state and exposes observable properties and commands. The View binds to those properties and automatically updates when they change.

## Problem

When UI controls directly reference domain objects, UI code becomes tangled with business logic and hard to test. Updating multiple UI elements when model data changes leads to manual synchronization and bugs.

MVVM solves this by making the ViewModel the single source of presentation state. Data binding synchronizes the View and ViewModel without manual update code.

## When to Use

- When the UI framework supports data binding or observable properties.
- When you want testable presentation logic without UI dependencies.
- When the View needs to react to state changes automatically.
- When multiple views render the same ViewModel state.

## When Not to Use

- When the UI framework has no data-binding support.
- When the application is simple enough that a direct MVC/MVP approach is clearer.
- When the team would put business logic in the ViewModel instead of keeping it in the Model/domain layer.

## Pros

1. Testable presentation logic without a UI.
2. Data binding reduces manual UI synchronization.
3. Clean separation between View, ViewModel, and Model.
4. ViewModels can be reused across multiple views.

## Cons

1. Can be overkill for simple UIs.
2. Data binding can make debugging harder when many bindings are involved.
3. ViewModels can grow large if too much logic is placed in them.

## Structure

```mermaid
classDiagram
    class User {
        -String name
        +getName() String
        +setName(String name) void
    }
    class UserViewModel {
        -User model
        -List listeners
        +getUsername() String
        +setUsername(String username) void
        +onUsernameChanged(Consumer listener) void
    }
    class UserView {
        -UserViewModel viewModel
        +simulateInput(String name) void
        -renderName(String name) void
    }
    class Client
    UserViewModel --> User : wraps
    UserView --> UserViewModel : binds to
    Client --> UserView : uses
```

```mermaid
sequenceDiagram
    participant User as Client
    participant View as UserView
    participant VM as UserViewModel
    participant Model as User
    User->>View: simulateInput("Alice")
    View->>VM: setUsername("Alice")
    VM->>Model: setName("Alice")
    VM->>View: notify username changed
    View->>View: renderName("Alice")
    View-->>User: updated UI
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

### ViewModel

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Consumer;

public class UserViewModel {
    private final User model;
    private final List<Consumer<String>> usernameListeners = new ArrayList<>();

    public UserViewModel(User model) {
        this.model = model;
    }

    public String getUsername() {
        return model.getName();
    }

    public void setUsername(String username) {
        model.setName(username);
        for (Consumer<String> listener : usernameListeners) {
            listener.accept(username);
        }
    }

    public void onUsernameChanged(Consumer<String> listener) {
        usernameListeners.add(listener);
    }
}
```

### View

```java
public class UserView {
    private final UserViewModel viewModel;

    public UserView(UserViewModel viewModel) {
        this.viewModel = viewModel;

        // Data binding: the View subscribes to ViewModel changes.
        viewModel.onUsernameChanged(this::renderName);
    }

    public void simulateInput(String name) {
        viewModel.setUsername(name);
    }

    private void renderName(String name) {
        System.out.println("User: " + name);
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        User model = new User();
        UserViewModel viewModel = new UserViewModel(model);
        UserView view = new UserView(viewModel);

        view.simulateInput("Alice");
    }
}
```

```mermaid
flowchart LR
    View["View"] <-->|"data binding"| VM["ViewModel"]
    VM <--> Model["Model"]
    Model --> Domain["Domain / Business Logic"]
```

## Related Patterns

- **MVC** uses a Controller; MVVM moves presentation logic into a ViewModel and uses data binding.
- **MVP** uses a Presenter and passive View without data binding.
- **Observer** underlies the change notification mechanism used by ViewModels.
- **Command** is often used to represent actions exposed by the ViewModel.
- **Mediator** can coordinate communication between multiple ViewModels or UI components.
