# Blackboard Pattern

> This pattern is an architectural pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Solve problems that cannot be handled by a single deterministic algorithm by coordinating several independent **knowledge sources** through a shared data store called the **blackboard**. A **controller** selects which knowledge source to activate next based on the current state of the blackboard.

## Problem

Problems such as speech recognition, planning, or diagnostics require combining different kinds of expertise or heuristics. No single component has all the knowledge, and the order of processing is opportunistic. Embedding all the logic in one component creates a brittle, monolithic solver that is hard to extend with new knowledge.

The Blackboard pattern separates the shared state from the specialists that contribute to it.

## When to Use

- When a problem has no deterministic algorithm and requires multiple heuristics.
- When new knowledge sources must be added easily over time.
- When different algorithms or data representations must cooperate.
- When the order of processing is data-driven and opportunistic.

## When Not to Use

- When a simple deterministic algorithm solves the problem.
- When strict performance or predictability is required.
- When the domain is well understood and the processing order is fixed.
- When a single component can reasonably own all the logic.

## Pros

1. Knowledge sources can be added or replaced independently.
2. Shared state enables collaboration between heterogeneous solvers.
3. Supports experimentation with different heuristics.
4. Separation of data and logic simplifies reasoning.

## Cons

1. The control strategy is often hard to design and tune.
2. Shared data can be inconsistent or accessed concurrently.
3. Hard to test and debug due to opportunistic execution.
4. Lacks guarantees on performance or termination.

## Structure

```mermaid
flowchart LR
    KS1["Knowledge Source A"] --> BB[("Blackboard")]
    KS2["Knowledge Source B"] --> BB
    KS3["Knowledge Source C"] --> BB
    BB --> KS1
    BB --> KS2
    BB --> KS3
    Ctrl["Controller"] --> KS1
    Ctrl --> KS2
    Ctrl --> KS3
    Ctrl --> BB
```

```mermaid
sequenceDiagram
    participant Ctrl as Controller
    participant BB as Blackboard
    participant KS as KnowledgeSource
    Ctrl->>BB: read current state
    Ctrl->>Ctrl: select applicable source
    Ctrl->>KS: activate(blackboard)
    KS->>BB: read needed data
    KS->>BB: write contribution
    BB-->>Ctrl: state changed
    Ctrl->>Ctrl: continue until solved
```

## Example (Java)

```java
import java.util.*;

public class Blackboard {
    private final Map<String, Object> state = new HashMap<>();

    public void put(String key, Object value) {
        state.put(key, value);
    }

    public Optional<Object> get(String key) {
        return Optional.ofNullable(state.get(key));
    }

    public boolean contains(String key) {
        return state.containsKey(key);
    }
}
```

```java
public interface KnowledgeSource {
    boolean canContribute(Blackboard blackboard);
    void contribute(Blackboard blackboard);
}
```

```java
public class Controller {
    private final Blackboard blackboard;
    private final List<KnowledgeSource> sources;

    public Controller(Blackboard blackboard, List<KnowledgeSource> sources) {
        this.blackboard = blackboard;
        this.sources = sources;
    }

    public void runUntilSolved(String solutionKey) {
        while (!blackboard.contains(solutionKey)) {
            KnowledgeSource next = sources.stream()
                    .filter(s -> s.canContribute(blackboard))
                    .findFirst()
                    .orElseThrow(() -> new IllegalStateException("No source can contribute"));
            next.contribute(blackboard);
        }
    }
}
```

## Related Patterns

- **Mediator** centralizes coordination, similar to the controller selecting knowledge sources.
- **Observer** can notify the controller when the blackboard changes.
- **Strategy** allows the control strategy to be swapped.
- **Repository** provides a persistent, shared data store similar to the blackboard.
- **Chain of Responsibility** differs because a single handler processes the request rather than many contributors sharing state.
- **Publish-Subscribe** can inform knowledge sources about new data in the blackboard.
