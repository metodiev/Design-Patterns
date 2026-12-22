# Scheduler Pattern

> This pattern is a concurrency pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Coordinate when and in what order concurrent tasks run by explicitly scheduling them according to timing, priority, or resource policies.

## Problem

When tasks compete for limited threads or must run at specific times or priorities, arrival order is not enough. Deadlines, periodic execution, and priority inversion require a component that decides which task runs next.

A Scheduler keeps pending tasks in a queue, orders them by policy, and dispatches them when due.

```mermaid
flowchart LR
    T["Submitted tasks"] --> Q["Scheduling queue (due time, priority)"]
    Q --> P["Scheduling policy"]
    P --> W1["Worker 1"]
    P --> W2["Worker 2"]
    W1 --> E["Execute task"]
    W2 --> E
```

## When to Use

- When tasks must run after a delay or periodically.
- When tasks have different priorities or deadlines.
- When you need to control concurrency and dispatch order centrally.

## When Not to Use

- When tasks are independent and immediate; a simple executor queue is enough.
- When deadlines require hard real-time guarantees that Java threads cannot provide.

## Pros

1. Centralizes timing and ordering policies.
2. Supports delayed, periodic, and priority-based execution.
3. Decouples task definition from dispatch.

## Cons

1. A scheduling queue can become a bottleneck or memory hotspot.
2. Policy errors can cause starvation or priority inversion.
3. Task dependencies and failure handling add complexity.

## Structure

```mermaid
sequenceDiagram
    participant Client
    participant Scheduler
    participant Queue as Scheduling Queue
    participant Worker
    Client->>Scheduler: schedule(task, delay, priority)
    Scheduler->>Queue: add scheduled task
    Scheduler->>Queue: peek earliest task
    Queue-->>Scheduler: task when due
    Scheduler->>Worker: execute(task)
    Worker->>Worker: task.run()
```

## Code Example (Java)

```java
import java.util.PriorityQueue;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class PriorityScheduler {
    private final PriorityQueue<Task> queue = new PriorityQueue<>();
    private final ExecutorService pool = Executors.newFixedThreadPool(2);
    private final Object monitor = new Object();
    private volatile boolean running = true;

    public void schedule(Runnable action, long delayMs, int priority) {
        synchronized (monitor) {
            queue.add(new Task(System.currentTimeMillis() + delayMs, priority, action));
            monitor.notifyAll();
        }
    }

    public void run() {
        while (running) {
            Task task = nextTask();
            if (task != null) {
                pool.execute(task.action);
            }
        }
    }

    private Task nextTask() {
        synchronized (monitor) {
            while (running) {
                Task head = queue.peek();
                if (head != null && head.due <= System.currentTimeMillis()) {
                    return queue.poll();
                }
                long waitMs = head == null ? 0 : head.due - System.currentTimeMillis();
                try {
                    monitor.wait(waitMs);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    return null;
                }
            }
            return null;
        }
    }

    public void shutdown() {
        running = false;
        synchronized (monitor) {
            monitor.notifyAll();
        }
        pool.shutdownNow();
    }

    private record Task(long due, int priority, Runnable action)
            implements Comparable<Task> {
        public int compareTo(Task other) {
            if (due != other.due) {
                return Long.compare(due, other.due);
            }
            return Integer.compare(other.priority, priority);
        }
    }

    public static void main(String[] args) throws InterruptedException {
        PriorityScheduler scheduler = new PriorityScheduler();
        scheduler.schedule(() -> System.out.println("normal"), 100, 1);
        scheduler.schedule(() -> System.out.println("urgent"), 100, 10);
        new Thread(scheduler::run, "scheduler").start();
        Thread.sleep(300);
        scheduler.shutdown();
    }
}
```

## Related Patterns

- **Thread Pool** executes the tasks dispatched by the scheduler.
- **Active Object** uses a scheduler to execute queued method requests.
- **Producer-Consumer** underlies the scheduling queue.
- **Guarded Suspension** is used when the dispatcher waits for a task to become due.
