# Observer Design Pattern

## Intent

Define a one-to-many dependency between objects so that when one object (the Subject/Publisher) changes state, all its dependents (Observers/Subscribers) are notified and updated automatically.

## Structure

```mermaid
classDiagram
    class Subject {
        <<interface>>
        +attach(Observer observer) void
        +detach(Observer observer) void
        +notifyObservers() void
    }
    class NewsAgency {
        -List observers
        -String news
        +addObserver(Observer observer) void
        +removeObserver(Observer observer) void
        +setNews(String news) void
        -notifyObservers() void
    }
    class Observer {
        <<interface>>
        +update(String message) void
    }
    class EmailSubscriber {
        -String email
        +update(String message) void
    }
    class SmsSubscriber {
        -String phone
        +update(String message) void
    }
    Subject <|.. NewsAgency
    Observer <|.. EmailSubscriber
    Observer <|.. SmsSubscriber
    NewsAgency --> Observer : notifies
```

```mermaid
sequenceDiagram
    participant Client
    participant Publisher as NewsAgency
    participant Email as EmailSubscriber
    participant SMS as SmsSubscriber
    Client->>Publisher: addObserver(email)
    Client->>Publisher: addObserver(sms)
    Client->>Publisher: setNews("Breaking News")
    Publisher->>Publisher: notifyObservers()
    Publisher->>Email: update("Breaking News")
    Publisher->>SMS: update("Breaking News")
    Email-->>Client: email notification
    SMS-->>Client: SMS notification
```

The main intent of the pattern is to create an event notification mechanism between objects.

1. The main intent of the pattern is to create an event notification mechanism between objects.
2. Think of the relationship between a publisher and subscriber:
   a. A Subscriber subscribes to a Publisher of events.
   b. When an event happens, the Publisher notifies all the Subscribers in its list that the event has happened.

The Observer Pattern is a behavioural design pattern in which an object, usually referred to as the Subject (for example, the Publisher in our examples), maintains a list of its dependents, called Observers (for example, Subscribers in our examples), and notifies them automatically of any state changes.

This pattern perfectly suits any process where data arrives from some input that is not available at a predefined moment, but instead arrives "at random" (for example, HTTP requests, user input from peripherals, distributed databases and blockchains, etc.).

The Observer Pattern is also a key part of the well-known and widely used Model-View-Controller (MVC) architectural pattern.

When to use:

1. Use the observer pattern when changes to the state of one object need to be 'known' by other objects. Especially when the actual set of the other objects is either unknown initially or changes dynamically throughout the lifecycle of the application.

2. Use it when an object or a set of objects need to 'observe' changes in other objects and need to be notified in real-time about those changes.


When not to use:

1. Because the order of notifications is potentially random, be careful about your requirements if the order of notifications is important.

## Pros

1. You can introduce new subscriber implementations without having to change the publisher's code. This is compatible with the Open/Closed Principle (OCP).
2. It supports the principle of loose coupling between objects that interact with each other.
3. You can establish relationships between objects dynamically at runtime.
4. The Observer pattern is the key to reactive behaviour.

## Cons

1. The order in which observers/subscribers are notified is potentially random.
2. Debugging notifications can be difficult given the random nature of notifications.

## Design Considerations

1. Look for elements in your business logic that need to be aware of state data changes.
   Break it down into two parts:
   a. The controller/receiver of the events. This will be your Publisher.
   b. The components that need to be aware of those changes. These will be Subscribers.

2. Declare the Publisher interface and define the contract for adding to and removing subscribers.
3. Create an abstract Publisher implementation with a mechanism for subscriber management and notification.
4. Identify the state data that will need to be 'observed' and create a concrete Publisher implementation for that state. Define a way for subscribers to get access to that state.
5. Create the specific implementations of subscribers that you need.


## Code

Step 1: Observer Interface

```java
public interface Observer {
    void update(String message);
}
```

## Step 2: Observable (Subject)

```java
import java.util.ArrayList;
import java.util.List;

public class NewsAgency {

    private List<Observer> observers = new ArrayList<>();
    private String news;

    public void addObserver(Observer observer) {
        observers.add(observer);
    }

    public void removeObserver(Observer observer) {
        observers.remove(observer);
    }

    public void setNews(String news) {
        this.news = news;
        notifyObservers();
    }

    private void notifyObservers() {
        for (Observer observer : observers) {
            observer.update(news);
        }
    }
}
```

## Step 3: Concrete Observers
Email Subscriber

```java
public class EmailSubscriber implements Observer {

    private String email;

    public EmailSubscriber(String email) {
        this.email = email;
    }

    @Override
    public void update(String message) {
        System.out.println("Email to " + email + ": " + message);
    }
}
```

SMS subscriber

```java
public class SmsSubscriber implements Observer {

    private String phone;

    public SmsSubscriber(String phone) {
        this.phone = phone;
    }

    @Override
    public void update(String message) {
        System.out.println("SMS to " + phone + ": " + message);
    }
}

```

## Usage:


```java
public class Main {
    public static void main(String[] args) {

        NewsAgency agency = new NewsAgency();

        Observer email1 = new EmailSubscriber("john@mail.com");
        Observer sms1 = new SmsSubscriber("+359888123456");

        agency.addObserver(email1);
        agency.addObserver(sms1);

        agency.setNews("Breaking News: Observer Pattern in Java!");
        agency.setNews("Second update: Java is still powerful!");
    }
}
```

```mermaid
flowchart LR
    A["NewsAgency.setNews(news)"] --> B["notifyObservers()"]
    B --> C["EmailSubscriber.update(news)"]
    B --> D["SmsSubscriber.update(news)"]
    C --> E["Send email"]
    D --> F["Send SMS"]
```

## Related Patterns

- **Mediator** centralizes communication between components, while Observer distributes notifications from one publisher to many subscribers.
- **Strategy** lets you change an algorithm, while Observer notifies about state changes.
- **State** changes an object's behavior, and the object can notify observers when its state transitions.

