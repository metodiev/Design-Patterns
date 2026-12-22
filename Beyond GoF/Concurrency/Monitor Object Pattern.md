# Monitor Object Pattern

> This pattern is a concurrency pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Synchronize concurrent method invocations on a shared object so that only one method runs at a time, using the object's monitor and condition variables to coordinate access to its state.

## Problem

When several threads access mutable state, locks scattered across callers lead to races, deadlocks, and forgotten unlocks. A Monitor Object encapsulates synchronization: every public method acquires the object's monitor, and threads waiting for a condition wait inside the monitor until another thread signals them.

```mermaid
flowchart LR
    T1["Thread 1"] -->|"put(item)"| M["Monitor Object (one lock)"]
    T2["Thread 2"] -->|"take()"| M
    M --> S["Synchronized state"]
    S -->|"condition not met"| W["Thread waits on condition"]
    S -->|"state changed"| N["Notifies waiting threads"]
```

## When to Use

- When multiple threads share mutable state behind a clear method interface.
- When operations must be mutually exclusive and callers should not manage locks.
- When threads need to wait for conditions such as "buffer full" or "buffer empty".
- When the critical sections are short and contention is moderate.

## When Not to Use

- When operations are long-running and blocking callers is unacceptable; use Active Object instead.
- When read operations dominate and should run concurrently; use Read-Write Lock.
- When synchronization spans multiple objects and simple per-object monitors risk deadlock.

## Pros

1. Encapsulates synchronization inside the object, simplifying callers.
2. Guarantees mutual exclusion without exposing locks.
3. Condition variables allow efficient waiting without busy spinning.
4. Easy to reason about and supported directly by Java's `synchronized`/`wait`/`notifyAll`.

## Cons

1. Serializes all callers, limiting throughput even for read-only operations.
2. Nested monitor calls can deadlock.
3. One condition variable can cause unnecessary wake-ups when conditions differ.
4. Long critical sections block every other thread.

## Structure

```mermaid
classDiagram
    class Client
    class WorkerThread
    class MonitorObject {
        -ReentrantLock lock
        -Condition notEmpty
        -Condition notFull
        -Deque buffer
        +put(String item) void
        +take() String
    }
    Client --> MonitorObject : calls synchronized methods
    WorkerThread --> MonitorObject : calls synchronized methods
```

```mermaid
sequenceDiagram
    participant Consumer
    participant Monitor as MonitorObject
    participant Producer
    Consumer->>Monitor: take()
    Monitor->>Monitor: acquire monitor
    alt buffer empty
        Monitor-->>Consumer: await notEmpty (releases lock)
        Producer->>Monitor: put("item")
        Monitor->>Monitor: acquire monitor, add item, signal notEmpty
        Monitor-->>Consumer: wake up and reacquire monitor
    end
    Monitor-->>Consumer: return "item"
```

## Code Example (Java)

```java
public class BoundedBuffer {
    private final String[] items;
    private int head = 0;
    private int tail = 0;
    private int count = 0;

    public BoundedBuffer(int capacity) {
        items = new String[capacity];
    }

    public synchronized void put(String item) throws InterruptedException {
        while (count == items.length) {
            wait();
        }
        items[tail] = item;
        tail = (tail + 1) % items.length;
        count++;
        notifyAll();
    }

    public synchronized String take() throws InterruptedException {
        while (count == 0) {
            wait();
        }
        String item = items[head];
        head = (head + 1) % items.length;
        count--;
        notifyAll();
        return item;
    }

    public static void main(String[] args) throws InterruptedException {
        BoundedBuffer buffer = new BoundedBuffer(2);
        Thread producer = new Thread(() -> {
            try {
                buffer.put("a");
                buffer.put("b");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });
        producer.start();
        System.out.println("Took: " + buffer.take());
        producer.join();
    }
}
```

## Related Patterns

- **Guarded Suspension** applies the same wait-loop idea to a single condition.
- **Producer-Consumer** is commonly implemented with a Monitor Object as its bounded buffer.
- **Active Object** avoids blocking callers instead of synchronizing them.
- **Read-Write Lock** allows concurrent readers, which a Monitor Object forbids.
- **Balking** rejects a call when the guard is false instead of waiting.
