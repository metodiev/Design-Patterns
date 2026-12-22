# Chain of Responsibility Pattern

## Intent

Avoid coupling the sender of a request to its receiver by giving more than one object a chance to handle the request. Chain the receiving objects and pass the request along the chain until an object handles it.

## Problem

Suppose a support system receives different kinds of issues: frequently asked questions, billing problems, and escalated complaints. Handling all of them in one class leads to a large conditional statement that knows about every case and every team.

The Chain of Responsibility pattern splits the logic into independent handler objects linked in a chain. Each handler decides whether it can process the request; if it cannot, it passes the request to the next handler.

```mermaid
flowchart LR
    A["Support request"] --> B["FaqHandler"]
    B -->|"not handled"| C["BillingHandler"]
    C -->|"not handled"| D["ManagerHandler"]
    D -->|"not handled"| E["Unresolved"]
    B -->|"handled"| F["Resolved"]
    C -->|"handled"| F
    D -->|"handled"| F
```

## When to Use

- When more than one object may handle a request and the handler is not known in advance.
- When you want to issue a request to one of several objects without specifying the receiver explicitly.
- When the set of objects that can handle a request should be specified dynamically.
- When you want to avoid coupling the sender to all possible receivers.

## When Not to Use

- When a request is guaranteed to be handled by exactly one known object.
- When the chain could become long and a request might go unhandled, causing unexpected behavior.
- When debugging or tracing requests across many handlers is difficult for your use case.

## Pros

1. You can control the order of request handling.
2. It follows the **Single Responsibility Principle**: each handler handles one concern.
3. It follows the **Open/Closed Principle**: new handlers can be added without changing existing code.
4. The sender is decoupled from the concrete receivers.

## Cons

1. Some requests might end up unhandled if the chain is not configured correctly.
2. Debugging can be harder because the request passes through multiple handlers.
3. A long chain can affect performance.
4. It can be tempting to use the pattern for simple conditional logic where a plain `if` would be clearer.

## Structure

```mermaid
classDiagram
    class Handler {
        <<interface>>
        +setNext(Handler next) Handler
        +handle(String request) void
    }
    class BaseHandler {
        <<abstract>>
        -Handler next
        +setNext(Handler next) Handler
        +handle(String request) void
    }
    class ConcreteHandlerA {
        +handle(String request) void
    }
    class ConcreteHandlerB {
        +handle(String request) void
    }
    class Client
    Handler <|.. BaseHandler
    BaseHandler <|-- ConcreteHandlerA
    BaseHandler <|-- ConcreteHandlerB
    BaseHandler --> Handler : next
    Client --> Handler : starts chain
```

```mermaid
sequenceDiagram
    participant Client
    participant Faq as FaqHandler
    participant Billing as BillingHandler
    participant Manager as ManagerHandler
    Client->>Faq: handle("billing refund")
    Faq->>Faq: canHandle("billing refund") returns false
    Faq->>Billing: handle("billing refund")
    Billing->>Billing: canHandle("billing refund") returns true
    Billing->>Billing: resolve("billing refund")
    Billing-->>Client: request resolved
```

## Design Considerations

1. Define a `Handler` interface with a method to handle a request and a method to set the next handler.
2. Create an abstract base handler to hold the next-handler reference and implement forwarding.
3. Implement concrete handlers that either handle the request or call the next handler.
4. Decide what happens when the request reaches the end of the chain (ignore it, throw an exception, or return an error).
5. Keep the chain configuration explicit so that the order is easy to understand and test.
6. Be careful with cycles: setting `next` incorrectly can create an infinite loop.

## Code Example (Java)

### Handler and Base Handler

```java
public abstract class SupportHandler {
    private SupportHandler next;

    public SupportHandler setNext(SupportHandler next) {
        this.next = next;
        return next;
    }

    public void handle(String issue) {
        if (canHandle(issue)) {
            resolve(issue);
        } else if (next != null) {
            next.handle(issue);
        } else {
            System.out.println("No handler could resolve: " + issue);
        }
    }

    protected abstract boolean canHandle(String issue);

    protected abstract void resolve(String issue);
}
```

### Concrete Handlers

```java
public class FaqHandler extends SupportHandler {
    @Override
    protected boolean canHandle(String issue) {
        return issue.toLowerCase().contains("password") || issue.toLowerCase().contains("how to");
    }

    @Override
    protected void resolve(String issue) {
        System.out.println("FAQ handler resolved: " + issue);
    }
}

public class BillingHandler extends SupportHandler {
    @Override
    protected boolean canHandle(String issue) {
        return issue.toLowerCase().contains("billing") || issue.toLowerCase().contains("invoice");
    }

    @Override
    protected void resolve(String issue) {
        System.out.println("Billing handler resolved: " + issue);
    }
}

public class ManagerHandler extends SupportHandler {
    @Override
    protected boolean canHandle(String issue) {
        return issue.toLowerCase().contains("complaint");
    }

    @Override
    protected void resolve(String issue) {
        System.out.println("Manager handler resolved: " + issue);
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        SupportHandler faq = new FaqHandler();
        SupportHandler billing = new BillingHandler();
        SupportHandler manager = new ManagerHandler();

        faq.setNext(billing).setNext(manager);

        faq.handle("How to reset my password");
        faq.handle("Billing invoice is wrong");
        faq.handle("I want to file a complaint");
        faq.handle("Unusual request");
    }
}
```

```mermaid
classDiagram
    class SupportHandler {
        <<abstract>>
        -SupportHandler next
        +setNext(SupportHandler next) SupportHandler
        +handle(String issue) void
        -canHandle(String issue) boolean
        -resolve(String issue) void
    }
    class FaqHandler {
        -canHandle(String issue) boolean
        -resolve(String issue) void
    }
    class BillingHandler {
        -canHandle(String issue) boolean
        -resolve(String issue) void
    }
    class ManagerHandler {
        -canHandle(String issue) boolean
        -resolve(String issue) void
    }
    SupportHandler <|-- FaqHandler
    SupportHandler <|-- BillingHandler
    SupportHandler <|-- ManagerHandler
    SupportHandler --> SupportHandler : next
```

## Related Patterns

- **Composite** can use Chain of Responsibility so that a request travels through a tree of components.
- **Decorator** also wraps objects in a chain, but Decorator adds behavior to every call, while Chain of Responsibility may stop at one handler.
- **Command** can be passed along a chain of handlers.
- **Observer** notifies all subscribers, whereas Chain of Responsibility stops when a handler processes the request.
