# Special Case Pattern

> This pattern is not one of the original Gang of Four (GoF) 23 patterns. It is a behavioral pattern that generalizes Null Object to exceptional or edge-case situations.

## Intent

Encapsulate a special situation in a dedicated object that implements the normal interface with behavior appropriate for that case.

## Problem

Edge cases such as guest users, missing customers, free plans, or out-of-stock products are often handled with conditionals spread across the codebase. A forgotten check can produce wrong totals, crashes, or data corruption.

A Special Case object represents the situation as a first-class collaborator, so clients use the same interface for normal and special cases.

## When to Use

- When a recurring special situation has well-defined behavior.
- When conditionals for that situation appear in multiple places.
- When clients should treat normal and special cases uniformly.

## When Not to Use

- When the situation is an error that should fail fast with an exception.
- When special behavior differs by context and cannot be encapsulated once.
- When a special object would silently hide missing data or misconfiguration.

## Pros

1. Removes scattered conditionals from clients.
2. Gives edge cases explicit names and tests.
3. Preserves a consistent interface via polymorphism.
4. Reduces missed edge-case checks.

## Cons

1. Can hide errors when a special object is used unintentionally.
2. Adds a class for each distinct special situation.
3. Special behavior may drift from the normal implementation.
4. Large interfaces are tedious to implement for each case.

## Structure

```mermaid
classDiagram
    class Account {
        <<interface>>
        +balanceInCents() long
        +canWithdraw(long cents) boolean
    }
    class StandardAccount {
        -long balance
        +balanceInCents() long
        +canWithdraw(long cents) boolean
    }
    class GuestAccount {
        +balanceInCents() long
        +canWithdraw(long cents) boolean
    }
    class CheckoutService {
        -Account account
        +checkout(long cents) boolean
    }
    class Client
    Account <|.. StandardAccount
    Account <|.. GuestAccount
    CheckoutService --> Account : delegates to special case
    Client --> CheckoutService : uses
```

```mermaid
sequenceDiagram
    participant Client
    participant Service as CheckoutService
    participant Guest as GuestAccount
    Client->>Service: checkout(2500)
    Service->>Guest: canWithdraw(2500)
    Guest-->>Service: false
    Service-->>Client: false
    Note over Guest: Neutral behavior avoids null checks
```

## Code Example (Java)

### Account Abstraction

```java
public interface Account {
    long balanceInCents();
    boolean canWithdraw(long cents);
}

public final class StandardAccount implements Account {
    private final long balanceInCents;

    public StandardAccount(long openingBalanceInCents) {
        this.balanceInCents = openingBalanceInCents;
    }

    @Override
    public long balanceInCents() {
        return balanceInCents;
    }

    @Override
    public boolean canWithdraw(long cents) {
        return cents > 0 && balanceInCents >= cents;
    }
}

public final class GuestAccount implements Account {
    @Override
    public long balanceInCents() {
        return 0;
    }

    @Override
    public boolean canWithdraw(long cents) {
        return false;
    }
}
```

### Service and Usage

```java
public final class CheckoutService {
    private final Account account;

    public CheckoutService(Account account) {
        this.account = account;
    }

    public boolean checkout(long cents) {
        return account.canWithdraw(cents);
    }
}

public class Main {
    public static void main(String[] args) {
        CheckoutService guestCheckout = new CheckoutService(new GuestAccount());
        System.out.println(guestCheckout.checkout(2500)); // false
    }
}
```

Use Special Case for valid, expected situations. Reserve exceptions for invalid states and configuration errors.

## Related Patterns

- **Null Object** is a Special Case for absence.
- **Strategy** swaps behavior; Special Case supplies behavior for an edge situation.
- **State** models lifecycle changes; Special Case handles a fixed condition.
- **Factory Method** can select the appropriate special case object.
