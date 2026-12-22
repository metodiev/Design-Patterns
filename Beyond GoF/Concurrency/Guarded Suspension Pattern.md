# Guarded Suspension Pattern

> This pattern is a concurrency pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Suspend a thread while a guard condition is false and resume it automatically once another thread makes the condition true.

## Problem

A thread often needs state or a resource that another thread will produce, such as an item in a queue or a completed computation. Busy waiting wastes CPU, and ad hoc blocking with flags is error-prone because wait predicates must be rechecked after every wake-up.

Guarded Suspension pairs each guarded operation with a lock and condition variable, checking the guard in a loop.

```mermaid
flowchart TD
    A["Thread calls guarded method"] --> B{"Guard true?"}
    B -->|"yes"| C["Perform operation"]
    B -->|"no"| D["Wait on condition (release lock)"]
    D --> E["Another thread changes state and signals"]
    E --> B
    C --> F["Return result"]
```

## When to Use

- When a consumer must wait until data or a resource is available.
- When a pool has no free items and callers should wait for one.
- When one thread signals completion and another thread waits for it, as in `Future.get`.
- When blocking is acceptable and no timeout is strictly required.

## When Not to Use

- When callers should fail fast instead of waiting; use Balking.
- When waiting could hold locks that other threads need to make progress.
- When strict real-time deadlines require timeout-aware or lock-free designs.

## Pros

1. Uses CPU efficiently compared with busy waiting.
2. Normalizes synchronization around a clear guard predicate.
3. Automatically resumes waiters when state changes.
4. Simple to implement with `wait`/`notify` or `Condition`.

## Cons

1. A missed or incorrect signal can cause a thread to wait forever.
2. Always requires a loop around the wait predicate.
3. Both sides must hold the same lock, adding coupling.
4. Notifications can wake more threads than necessary.

## Structure

```mermaid
classDiagram
    class GuardedQueue {
        -ReentrantLock lock
        -Condition notEmpty
        -Deque items
        +put(String item) void
        +take() String
    }
    class Producer
    class Consumer
    Producer --> GuardedQueue : puts items
    Consumer --> GuardedQueue : takes items
```

```mermaid
sequenceDiagram
    participant Consumer
    participant Queue as GuardedQueue
    participant Producer
    Consumer->>Queue: take()
    Queue->>Queue: while items is empty wait()
    Producer->>Queue: put("task")
    Queue->>Queue: add item and signal
    Queue-->>Consumer: return "task"
    Note over Consumer,Queue: The guard is rechecked after every wake-up
```

## Code Example (Java)

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public class GuardedQueue {
    private final Deque<String> items = new ArrayDeque<>();
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notEmpty = lock.newCondition();

    public void put(String item) {
        lock.lock();
        try {
            items.addLast(item);
            notEmpty.signal();
        } finally {
            lock.unlock();
        }
    }

    public String take() throws InterruptedException {
        lock.lock();
        try {
            while (items.isEmpty()) {
                notEmpty.await();
            }
            return items.removeFirst();
        } finally {
            lock.unlock();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        GuardedQueue queue = new GuardedQueue();
        Thread producer = new Thread(() -> {
            try {
                Thread.sleep(100);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
            queue.put("task-1");
        });
        producer.start();
        System.out.println("Received: " + queue.take());
        producer.join();
    }
}
```

## Related Patterns

- **Monitor Object** uses the same condition-wait mechanics to protect an object's state.
- **Balking** is the non-blocking alternative that returns when the guard is false.
- **Producer-Consumer** relies on guarded suspension inside its blocking queue.
- **Thread Pool** workers are suspended on a guarded queue until tasks arrive.
- **Future / Promise** uses guarded suspension when callers wait for a result.
