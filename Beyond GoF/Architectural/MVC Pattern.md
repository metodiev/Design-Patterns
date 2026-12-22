# MVC (Model-View-Controller) Pattern

> This pattern is an architectural pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Separate an application into three interconnected parts:

- **Model** — domain data and business logic.
- **View** — presentation of the model.
- **Controller** — handles user input and updates the model and view.

## Problem

When user interface code, business rules, and data access are mixed together, the application becomes hard to test, reuse, and maintain. A change to the UI can break business logic, and business logic cannot be reused with a different interface.

MVC separates these concerns so that each part can evolve independently.

## When to Use

- When an application has a user interface and non-trivial business logic.
- When you want to reuse the same model with different views.
- When you want to test business logic independently from the UI.
- When multiple developers work on UI and domain logic separately.

## When Not to Use

- When the application is a small script or single-purpose tool.
- When the UI is trivial and the overhead of three layers is not justified.
- When the team cannot maintain clear boundaries between layers.

## Pros

1. Separates concerns and improves maintainability.
2. Makes the model easier to unit test.
3. Allows multiple views for the same model.
4. Supports parallel development of UI and business logic.
5. Fits naturally with the **Observer** pattern for view updates.

## Cons

1. Adds indirection and more classes.
2. Controllers can become bloated if responsibilities are not kept in check.
3. In web frameworks, the term MVC is often used loosely, which can cause confusion.

## Structure

```mermaid
classDiagram
    class User {
        -String name
        +getName() String
        +setName(String name) void
    }
    class UserView {
        +render(String name) void
    }
    class UserController {
        -User model
        -UserView view
        +setUserName(String name) void
        +updateView() void
    }
    class Client
    UserController --> User : updates
    UserController --> UserView : updates
    Client --> UserController : sends input
```

```mermaid
sequenceDiagram
    participant User as Client
    participant Controller as UserController
    participant Model as User
    participant View as UserView
    User->>Controller: setUserName("Alice")
    Controller->>Model: setName("Alice")
    Controller->>Controller: updateView()
    Controller->>View: render("Alice")
    View-->>User: display updated user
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

### View

```java
public class UserView {
    public void render(String name) {
        System.out.println("User: " + name);
    }
}
```

### Controller

```java
public class UserController {
    private final User model;
    private final UserView view;

    public UserController(User model, UserView view) {
        this.model = model;
        this.view = view;
    }

    public void setUserName(String name) {
        model.setName(name);
        updateView();
    }

    private void updateView() {
        view.render(model.getName());
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        User model = new User();
        UserView view = new UserView();
        UserController controller = new UserController(model, view);

        controller.setUserName("Alice");
    }
}
```

```mermaid
flowchart LR
    A["User input"] --> B["Controller"]
    B --> C["Model"]
    C --> D["Business rules"]
    C --> E["View"]
    E --> F["Rendered output"]
```

## Related Patterns

- **Observer** is commonly used to notify views when the model changes.
- **Strategy** can select different rendering or validation strategies.
- **Composite** can represent nested view components.
- **Facade** can simplify access to a complex model.
- **MVP** and **MVVM** are variations of MVC with different responsibilities for the view and presenter/view-model.
