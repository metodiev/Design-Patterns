# Transaction Script Pattern

> This pattern is an enterprise application pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Organize business logic as one procedural procedure per request or transaction, where each script handles input, validation, computation, and persistence for a single use case.

## Problem

Some applications have simple business rules that do not justify a rich object model. Spreading that logic across services and entities adds ceremony. A Transaction Script keeps each use case as a self-contained procedure, making the flow easy to read and change.

## When to Use

- When business logic is simple and mostly sequential.
- When each request maps naturally to one procedure.
- When a rich Domain Model would be over-engineering.
- When you want rapid development and straightforward debugging.

## When Not to Use

- When business rules are complex or shared across many use cases.
- When behavior is duplicated across multiple scripts.
- When you need a rich domain model with invariants and polymorphism.
- When the system will grow into many interacting business rules.

## Pros

1. Simple and easy to understand.
2. Fast to implement for small applications.
3. Keeps each use case isolated and readable.
4. Works well with simple data gateways or raw SQL.

## Cons

1. Business rules can be duplicated across scripts.
2. Complex logic becomes procedural and brittle.
3. Hard to reuse behavior between transactions.
4. Testing often requires database access unless gateways are abstracted.

## Structure

```mermaid
classDiagram
    class TransactionScript {
        <<interface>>
        +execute(TransferRequest request) void
    }
    class TransferMoneyScript {
        -AccountGateway accounts
        +execute(TransferRequest request) void
    }
    class TransferRequest {
        +long fromId
        +long toId
        +long amount
    }
    class AccountGateway {
        <<interface>>
        +find(long id) AccountRecord
        +update(AccountRecord account) void
    }
    TransactionScript <|.. TransferMoneyScript
    TransferMoneyScript --> TransferRequest : accepts
    TransferMoneyScript --> AccountGateway : uses
```

```mermaid
sequenceDiagram
    participant Client
    participant Script as TransferMoneyScript
    participant GW as AccountGateway
    participant DB as Database
    Client->>Script: execute(request)
    Script->>GW: find(fromId)
    GW->>DB: SELECT id, balance FROM accounts WHERE id = ?
    DB-->>GW: row
    GW-->>Script: AccountRecord
    Script->>GW: find(toId)
    GW->>DB: SELECT id, balance FROM accounts WHERE id = ?
    DB-->>GW: row
    GW-->>Script: AccountRecord
    Script->>Script: validate and compute balances
    Script->>GW: update(from)
    Script->>GW: update(to)
    GW->>DB: UPDATE accounts SET balance = ?
    Script-->>Client: done
```

## Code Example (Java)

```java
public record TransferRequest(long fromId, long toId, long amount) {
}

public record AccountRecord(long id, long balance) {
}

public interface AccountGateway {
    AccountRecord find(long id);
    void update(AccountRecord account);
}
```

### Transaction Script

```java
public class TransferMoneyScript {
    private final AccountGateway accounts;

    public TransferMoneyScript(AccountGateway accounts) {
        this.accounts = accounts;
    }

    public void execute(TransferRequest request) {
        AccountRecord from = accounts.find(request.fromId());
        AccountRecord to = accounts.find(request.toId());

        if (from.balance() < request.amount()) {
            throw new IllegalStateException("Insufficient funds");
        }

        accounts.update(new AccountRecord(from.id(), from.balance() - request.amount()));
        accounts.update(new AccountRecord(to.id(), to.balance() + request.amount()));
    }
}
```

### Usage

```java
AccountGateway gateway = new JdbcAccountGateway(connection);
TransferMoneyScript script = new TransferMoneyScript(gateway);

script.execute(new TransferRequest(1, 2, 500));
```

## Related Patterns

- **Domain Model** is the alternative for complex business logic.
- **Table Data Gateway** and **Row Data Gateway** provide simple persistence for scripts.
- **Service Layer** can expose Transaction Scripts as application entry points.
