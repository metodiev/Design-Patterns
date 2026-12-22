# Strangler Fig Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Incrementally migrate a legacy system to a new implementation by routing requests through a facade and progressively redirecting traffic to new components.

The name comes from the strangler fig vine, which grows around a tree and gradually replaces it while keeping the tree alive.

## Problem

Replacing a large, mission-critical legacy system in one big-bang rewrite is risky. The system has accumulated behavior and business rules that are hard to reproduce. A full rewrite can take years and often fails or stalls, while the old system must keep running.

Strangler Fig lets you replace pieces gradually while the old system serves the remaining functionality.

## When to Use

- When migrating a legacy system that must remain available.
- When the system is too large for a single rewrite.
- When you can route traffic at a boundary such as a proxy or gateway.
- When you can deliver value incrementally.

## When Not to Use

- When the system is small enough to replace in a single cutover.
- When routing traffic through an intermediary is impossible or too costly.
- When legacy behavior cannot be identified or isolated.
- When the old system can be retired immediately.

## Pros

1. Reduces risk by migrating incrementally.
2. Keeps the system running during migration.
3. Delivers value early and allows course corrections.
4. Lets teams learn and adjust before replacing more functionality.

## Cons

1. Period costs to run old and new systems in parallel.
2. Requires a reliable routing facade and coexistence strategy.
3. Data synchronization between systems can be complex.
4. Partial migrations can linger if not managed.

## Structure

```mermaid
flowchart LR
    Client["Clients"] --> Facade["Strangler facade"]
    Facade -->|"migrated routes"| New["New implementation"]
    Facade -->|"remaining routes"| Legacy["Legacy system"]
    New --> Store["Shared data store"]
    Legacy --> Store
```

```mermaid
sequenceDiagram
    participant Client
    participant Facade as StranglerFacade
    participant New as NewService
    participant Legacy as LegacySystem
    Client->>Facade: request(resource)
    alt route migrated
        Facade->>New: forward(request)
        New-->>Facade: response
        Facade-->>Client: response
    else route still legacy
        Facade->>Legacy: forward(request)
        Legacy-->>Facade: response
        Facade-->>Client: response
    end
```

## Example (Java)

```java
import java.util.Set;
import java.util.function.Function;

public class StranglerFacade {
    private final Set<String> migratedRoutes;
    private final Function<String, String> legacy;
    private final Function<String, String> modern;

    public StranglerFacade(Set<String> migratedRoutes,
                           Function<String, String> legacy,
                           Function<String, String> modern) {
        this.migratedRoutes = migratedRoutes;
        this.legacy = legacy;
        this.modern = modern;
    }

    public String handle(String route) {
        if (migratedRoutes.contains(route)) {
            return modern.apply(route);
        }
        return legacy.apply(route);
    }
}
```

### Usage

```java
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        StranglerFacade facade = new StranglerFacade(
            Set.of("/orders"),
            route -> "legacy response for " + route,
            route -> "new response for " + route);

        System.out.println(facade.handle("/orders"));
        System.out.println(facade.handle("/customers"));
    }
}
```

Migrate one feature or route at a time. Use feature flags or percentage rollouts to shift traffic, verify behavior against the legacy system, and remove legacy code once a route is retired.

## Related Patterns

- **Facade** provides a single entry point; Strangler Fig uses a facade to route between old and new.
- **Proxy** can intercept and redirect requests during migration.
- **Adapter** can reconcile interfaces between legacy and new components.
- **Branch by Abstraction** is a related technique for incremental change inside a codebase.
- **Sidecar** can host the routing proxy.
- **Service Registry** can help locate new services during migration.
