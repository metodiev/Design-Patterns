# Proxy Pattern

## Intent

Provide a surrogate or placeholder for another object to control access to it.

A Proxy implements the same interface as the real object and delegates requests to it, while adding behavior such as lazy initialization, access control, caching, logging, or remote communication.

## Problem

Sometimes you need to control how and when a client accesses an object. For example:

- A large image should be loaded from disk only when it is actually displayed.
- A service should only be called by authorized clients.
- Expensive results should be cached.
- A remote service should look like a local object.

Modifying the real class to add these concerns violates the Single Responsibility Principle. The Proxy pattern adds a separate object with the same interface that controls access to the real subject.

## When to Use

- **Virtual proxy:** delay the creation or loading of an expensive object until it is needed.
- **Protection proxy:** control access to an object based on permissions.
- **Caching proxy:** cache results of expensive operations.
- **Remote proxy:** represent an object that lives in another process or on another machine.
- **Logging proxy:** record requests before or after forwarding them.

## When Not to Use

- When access control or lazy loading is not needed; direct use of the real object is simpler.
- When the proxy interface becomes complex and duplicates too much of the real object's API.
- When performance overhead of an extra indirection is unacceptable.

## Pros

1. You can control access to the real object without changing it.
2. It follows the **Open/Closed Principle**: a proxy can be introduced without modifying the real subject or the client.
3. It follows the **Single Responsibility Principle**: access control, caching, and logging are separated from business logic.
4. A virtual proxy can improve startup time and resource usage.

## Cons

1. The code becomes more complex because of additional classes.
2. The proxy can introduce latency or extra call layers.
3. The client may need to know that it is working with a proxy when behavior differs (for example, lazy loading exceptions).

## Structure

```mermaid
classDiagram
    class Subject {
        <<interface>>
        +request() void
    }
    class RealSubject {
        +request() void
    }
    class Proxy {
        -RealSubject realSubject
        +request() void
        -checkAccess() boolean
    }
    class Client
    Subject <|.. RealSubject
    Subject <|.. Proxy
    Proxy --> RealSubject : delegates to
    Client --> Subject : uses
```

```mermaid
sequenceDiagram
    participant Client
    participant Proxy as ImageProxy
    participant Real as RealImage
    Client->>Proxy: display()
    alt real image not loaded
        Proxy->>Real: new RealImage("photo.jpg")
        Proxy->>Real: loadFromDisk()
    end
    Proxy->>Real: display()
    Real-->>Proxy: image rendered
    Proxy-->>Client: done
```

## Design Considerations

1. Define a common interface for the real subject and the proxy.
2. Keep a reference to the real subject inside the proxy.
3. Decide when the real subject should be created: eagerly in the constructor or lazily on first use.
4. Implement the control logic (access check, cache lookup, logging) before delegating.
5. Consider thread safety for lazy initialization and caching in concurrent environments.
6. Be careful with `equals`, `hashCode`, and identity: the proxy and real subject are different objects.

## Code Example (Java): Virtual Proxy

### Subject

```java
public interface Image {
    void display();
}
```

### Real Subject

```java
public class RealImage implements Image {
    private final String fileName;

    public RealImage(String fileName) {
        this.fileName = fileName;
        loadFromDisk();
    }

    private void loadFromDisk() {
        System.out.println("Loading image from disk: " + fileName);
    }

    @Override
    public void display() {
        System.out.println("Displaying image: " + fileName);
    }
}
```

### Proxy

```java
public class ImageProxy implements Image {
    private final String fileName;
    private RealImage realImage;

    public ImageProxy(String fileName) {
        this.fileName = fileName;
    }

    @Override
    public synchronized void display() {
        if (realImage == null) {
            realImage = new RealImage(fileName);
        }
        realImage.display();
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Image image = new ImageProxy("photo.jpg");

        // The real image is not loaded until display() is called.
        System.out.println("Proxy created");
        image.display();
        image.display(); // Reuses the already loaded real image
    }
}
```

### Protection Proxy Sketch

A protection proxy checks permissions before delegating:

```java
public class ProtectedDocumentProxy implements Document {
    private final Document document;
    private final User user;

    public ProtectedDocumentProxy(Document document, User user) {
        this.document = document;
        this.user = user;
    }

    @Override
    public String read() {
        if (!user.hasPermission("READ_DOCUMENT")) {
            throw new SecurityException("Access denied");
        }
        return document.read();
    }
}
```

```mermaid
classDiagram
    class Image {
        <<interface>>
        +display() void
    }
    class RealImage {
        -String fileName
        +RealImage(String fileName)
        -loadFromDisk() void
        +display() void
    }
    class ImageProxy {
        -String fileName
        -RealImage realImage
        +display() void
    }
    Image <|.. RealImage
    Image <|.. ImageProxy
    ImageProxy --> RealImage : lazy creates and delegates
```

## Related Patterns

- **Adapter** changes an interface; Proxy keeps the same interface.
- **Decorator** adds responsibilities; Proxy controls access.
- **Facade** simplifies access to a subsystem; Proxy controls access to a single object.
- **Flyweight** shares objects; Proxy can cache expensive real subjects.
- **Lazy initialization** is a common implementation technique used by virtual proxies.
