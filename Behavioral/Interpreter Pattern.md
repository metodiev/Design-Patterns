# Interpreter Pattern

## Intent

Given a language, define a representation for its grammar along with an interpreter that uses the representation to interpret sentences in the language.

## Problem

You need to evaluate simple expressions or a small domain-specific language (DSL), such as arithmetic expressions, search queries, or configuration rules. Writing custom parsing and evaluation logic with nested conditionals quickly becomes hard to extend and maintain.

The Interpreter pattern represents each grammar rule as a class. Each expression class knows how to interpret itself, usually by recursively calling `interpret()` on its child expressions.

```mermaid
flowchart TD
    Mul["MultiplyExpression (*)"] --> Add["AddExpression (+)"]
    Mul --> Two["NumberExpression (2)"]
    Add --> VarA["VariableExpression (a)"]
    Add --> VarB["VariableExpression (b)"]
```

For example, `(a + b) * 2` is represented by a tree of expressions.

## When to Use

- When the grammar is simple and stable.
- When efficiency is not a critical concern.
- When you want to evaluate expressions represented as syntax trees.
- When you need a small DSL whose rules map naturally to classes.

## When Not to Use

- When the grammar is complex or likely to grow frequently. Use a parser generator or an existing parsing library instead.
- When performance is critical and the recursive interpretation overhead is too high.
- When the language requires sophisticated error recovery, optimizations, or tooling.

## Pros

1. It is easy to change and extend the grammar because each rule is a class.
2. It follows the **Open/Closed Principle** for adding new expression types.
3. It is simple to implement for small grammars.
4. It makes the grammar explicit and easy to understand.

## Cons

1. The number of classes can grow quickly as the grammar grows.
2. Complex grammars become hard to maintain.
3. It can be inefficient because interpretation traverses the expression tree recursively.
4. It is rarely the right choice for production programming languages.

## Structure

```mermaid
classDiagram
    class Context {
        -Map variables
        +get(String name) int
        +set(String name, int value) void
    }
    class AbstractExpression {
        <<interface>>
        +interpret(Context context) int
    }
    class TerminalExpression {
        -String name
        +interpret(Context context) int
    }
    class NonterminalExpression {
        -AbstractExpression left
        -AbstractExpression right
        +interpret(Context context) int
    }
    AbstractExpression <|.. TerminalExpression
    AbstractExpression <|.. NonterminalExpression
    NonterminalExpression --> AbstractExpression : left
    NonterminalExpression --> AbstractExpression : right
    TerminalExpression ..> Context : reads
```

```mermaid
sequenceDiagram
    participant Client
    participant Mul as MultiplyExpression
    participant Add as AddExpression
    participant VarA as VariableExpression
    participant Context
    Client->>Mul: interpret(context)
    Mul->>Add: interpret(context)
    Add->>VarA: interpret(context)
    VarA->>Context: get("a")
    Context-->>VarA: 10
    Add-->>Mul: 10 + b value
    Mul-->>Client: result
```

## Design Considerations

1. Define a common `Expression` interface with an `interpret(Context)` method.
2. Create a terminal expression for literals or variables.
3. Create nonterminal expressions for grammar rules that combine child expressions.
4. Pass a `Context` object that holds external state such as variable values.
5. Keep the grammar small; if it grows, switch to a parser generator.
6. Consider the **Composite** pattern: expression trees and composite objects are structurally very similar.

## Code Example (Java)

### Context and Expression Interface

```java
import java.util.HashMap;
import java.util.Map;

public class Context {
    private final Map<String, Integer> variables = new HashMap<>();

    public void set(String name, int value) {
        variables.put(name, value);
    }

    public int get(String name) {
        if (!variables.containsKey(name)) {
            throw new IllegalArgumentException("Unknown variable: " + name);
        }
        return variables.get(name);
    }
}

public interface Expression {
    int interpret(Context context);
}
```

### Terminal Expressions

```java
public class NumberExpression implements Expression {
    private final int value;

    public NumberExpression(int value) {
        this.value = value;
    }

    @Override
    public int interpret(Context context) {
        return value;
    }
}

public class VariableExpression implements Expression {
    private final String name;

    public VariableExpression(String name) {
        this.name = name;
    }

    @Override
    public int interpret(Context context) {
        return context.get(name);
    }
}
```

### Nonterminal Expressions

```java
public class AddExpression implements Expression {
    private final Expression left;
    private final Expression right;

    public AddExpression(Expression left, Expression right) {
        this.left = left;
        this.right = right;
    }

    @Override
    public int interpret(Context context) {
        return left.interpret(context) + right.interpret(context);
    }
}

public class MultiplyExpression implements Expression {
    private final Expression left;
    private final Expression right;

    public MultiplyExpression(Expression left, Expression right) {
        this.left = left;
        this.right = right;
    }

    @Override
    public int interpret(Context context) {
        return left.interpret(context) * right.interpret(context);
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Context context = new Context();
        context.set("a", 10);
        context.set("b", 5);

        // (a + b) * 2
        Expression expression = new MultiplyExpression(
                new AddExpression(
                        new VariableExpression("a"),
                        new VariableExpression("b")
                ),
                new NumberExpression(2)
        );

        System.out.println("Result: " + expression.interpret(context)); // 30
    }
}
```

```mermaid
classDiagram
    class Expression {
        <<interface>>
        +interpret(Context context) int
    }
    class NumberExpression {
        -int value
        +interpret(Context context) int
    }
    class VariableExpression {
        -String name
        +interpret(Context context) int
    }
    class AddExpression {
        -Expression left
        -Expression right
        +interpret(Context context) int
    }
    class MultiplyExpression {
        -Expression left
        -Expression right
        +interpret(Context context) int
    }
    class Context {
        -Map variables
        +get(String name) int
        +set(String name, int value) void
    }
    Expression <|.. NumberExpression
    Expression <|.. VariableExpression
    Expression <|.. AddExpression
    Expression <|.. MultiplyExpression
    AddExpression --> Expression : left and right
    MultiplyExpression --> Expression : left and right
    VariableExpression ..> Context
```

## Related Patterns

- **Composite** is often used together with Interpreter to represent expression trees.
- **Visitor** can be used to add operations to an expression hierarchy without changing the expression classes.
- **Iterator** can traverse the expression tree.
- **Flyweight** can share terminal expressions such as numbers or variables.
- **Factory Method** can help create expression trees.
