# Singleton Pattern

## Intent

Ensure that a class has only one instance and provide a global point of access to it.

The Singleton pattern is useful when exactly one object is needed to coordinate actions across the system, such as a configuration manager, logging service, connection pool, or cache.

## Structure

```mermaid
classDiagram
    class Singleton {
        -Singleton instance
        -Singleton()
        +getInstance() Singleton
    }
    class Client
    Client ..> Singleton : calls getInstance()
    note for Singleton "Private constructor prevents direct instantiation"
```

```mermaid
sequenceDiagram
    participant Client
    participant Singleton
    Client->>Singleton: getInstance()
    alt instance does not exist
        Singleton->>Singleton: new Singleton()
        Singleton-->>Client: new instance
    else instance already exists
        Singleton-->>Client: existing instance
    end
```

## Variants

1. Classic GoF Singleton in Java
   a. This will give us most simple and generic version
   b. We will control constructor access
   c. Instantiation will be through a static method

2. Eager and Lazy versions of the Gof Singleton
   a. We will explore the different ways that we could control the instantiation of the Singleton instance.

3. Thread-Safe version of the GoF Singleton
     a. We will look at how to make the implementation of thread-safe
     b. We will also explore and analyze the performance cost of such this implementation.


## Lazy Instantiation Singleton in Java

```java
public class Singleton {
    private static Singleton instance;

    private Singleton() {
        // Private constructor prevents direct instantiation.
    }

    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

> Note: the lazy version above is not thread-safe. See the thread-safe implementations below.

## Eager Loading Singleton in Java

```java
public class EagerSingleton {
    private static final EagerSingleton INSTANCE = new EagerSingleton();

    private EagerSingleton() {
        // Private constructor prevents instantiation.
    }

    public static EagerSingleton getInstance() {
        return INSTANCE;
    }
}
```

## Thread-safe Singleton Implementation

The classic synchronized method makes `getInstance()` safe, at the cost of locking on every call:

```java
public class SingletonThreadSafe {
    private static SingletonThreadSafe instance;

    private SingletonThreadSafe() {
        // Private constructor
    }

    public static synchronized SingletonThreadSafe getInstance() {
        if (instance == null) {
            instance = new SingletonThreadSafe();
        }
        return instance;
    }
}
```

### Double-Checked Locking

Double-checked locking avoids taking the lock once the instance has been initialized:

```java
public class DoubleCheckedSingleton {
    private static volatile DoubleCheckedSingleton instance;

    private DoubleCheckedSingleton() {
        // Private constructor
    }

    public static DoubleCheckedSingleton getInstance() {
        if (instance == null) {
            synchronized (DoubleCheckedSingleton.class) {
                if (instance == null) {
                    instance = new DoubleCheckedSingleton();
                }
            }
        }
        return instance;
    }
}
```

The `volatile` keyword is required so that other threads see the fully constructed object.

### Initialization-on-Demand Holder

This version is lazy, thread-safe, and does not require synchronization:

```java
public class HolderSingleton {
    private HolderSingleton() {
        // Private constructor
    }

    private static class Holder {
        private static final HolderSingleton INSTANCE = new HolderSingleton();
    }

    public static HolderSingleton getInstance() {
        return Holder.INSTANCE;
    }
}
```

### Enum Singleton

An enum singleton is concise and protects against reflection and serialization attacks:

```java
public enum EnumSingleton {
    INSTANCE;

    public void doSomething() {
        // Business logic
    }
}
```

```mermaid
flowchart TD
    A["Need a Singleton?"] --> B{"Eager initialization acceptable?"}
    B -->|Yes| C["EagerSingleton"]
    B -->|No| D{"Need protection from reflection and serialization?"}
    D -->|Yes| E["EnumSingleton"]
    D -->|No| F{"Lazy and thread-safe?"}
    F -->|Yes| G["Initialization-on-Demand Holder or double-checked locking"]
    F -->|No| H["LazySingleton (single-threaded only)"]
```

## Singleton Pattern Basic Logger Implementation

A logger is a good real-world Singleton candidate: all parts of the application should write to the same configured log destination.

```java
import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;
import java.net.InetAddress;
import java.time.LocalDateTime;

public final class BasicLogger {
    private static final BasicLogger INSTANCE = new BasicLogger("application.log");

    private final PrintWriter writer;

    private BasicLogger(String fileName) {
        try {
            // Open the given file in append mode.
            this.writer = new PrintWriter(new FileWriter(fileName, true));
        } catch (IOException e) {
            throw new ExceptionInInitializerError(e);
        }
    }

    public static BasicLogger getInstance() {
        return INSTANCE;
    }

    public synchronized void log(String message) {
        writer.println(decorate(message));
        writer.flush(); // Ensure the message is written immediately.
    }

    private String decorate(String message) {
        try {
            String computerName = InetAddress.getLocalHost().getHostName();
            LocalDateTime now = LocalDateTime.now();
            return String.format("[%s] [%s] %s", computerName, now, message);
        } catch (IOException e) {
            // Fallback if hostname can't be resolved.
            LocalDateTime now = LocalDateTime.now();
            return String.format("[Unknown Host] [%s] %s", now, message);
        }
    }
}
```

```mermaid
classDiagram
    class BasicLogger {
        -BasicLogger INSTANCE
        -PrintWriter writer
        -BasicLogger(String fileName)
        +getInstance() BasicLogger
        +log(String message) void
        -decorate(String message) String
    }
    class Client
    Client ..> BasicLogger : getInstance().log(message)
```

## Related Patterns

- **Abstract Factory**, **Builder**, and **Factory Method** also control object creation, but they focus on creating families or representations rather than a single shared instance.
- **Facade** objects are often implemented as Singletons when a single access point to a subsystem is needed.
- Be careful with global state and testability: consider dependency injection where possible.
