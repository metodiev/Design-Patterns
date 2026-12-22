# Single Responsibility Principle (SRP)

A class should have only one reason to change. Each class should have only one central responsibility.

## Violation

`UserSettings` has two responsibilities: changing the user's email and checking authorization.

```mermaid
classDiagram
    class UserSettings {
        -User user
        +changeEmail(String newEmail) void
        -checkAccess(User user) boolean
    }
    class User {
        -String email
        +setEmail(String email) void
    }
    UserSettings --> User
    note for UserSettings "Two reasons to change: email logic and access control"
```

```java
public class UserSettings {
    private final User user;

    public UserSettings(User user) {
        this.user = user;
    }

    public void changeEmail(String newEmail) {
        if (checkAccess(user)) {
            user.setEmail(newEmail);
            System.out.println("Email changed");
        }
    }

    private boolean checkAccess(User user) {
        // Logic to check whether the user has access rights
        return true;
    }
}
```

## Refactored Design

Move access control into a separate `SecurityService`. `UserSettings` now has one responsibility: changing settings.

```mermaid
classDiagram
    class UserSettings {
        -User user
        -SecurityService securityService
        +UserSettings(User user, SecurityService securityService)
        +changeEmail(String newEmail) void
    }
    class SecurityService {
        +hasAccess(User user) boolean
    }
    class User {
        -String email
        +setEmail(String email) void
    }
    UserSettings --> User
    UserSettings --> SecurityService
```

```java
public class UserSettings {
    private final User user;
    private final SecurityService securityService;

    public UserSettings(User user, SecurityService securityService) {
        this.user = user;
        this.securityService = securityService;
    }

    public void changeEmail(String newEmail) {
        if (securityService.hasAccess(user)) {
            user.setEmail(newEmail);
            System.out.println("Email changed");
        }
    }
}

public class SecurityService {
    public boolean hasAccess(User user) {
        // Check if the user has access rights
        return true;
    }
}
```

## Benefits

- Each class has a single reason to change.
- Access control can be tested and reused independently.
- Changes to access rules do not affect email settings logic.

```mermaid
flowchart LR
    A["UserSettings"] --> B["Change email"]
    A --> C["SecurityService"]
    C --> D["Check access"]
    B --> E["Update User.email"]
```
