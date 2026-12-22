# Thread Pool Pattern

> This pattern is a concurrency pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Manage a pool of reusable worker threads that execute submitted tasks, limiting concurrency and avoiding the overhead of creating and destroying a thread for every task.

## Problem

Creating a new thread for every task is expensive and can exhaust operating system resources. Unlimited thread creation can also overload the CPU and make latency unpredictable.

A thread pool keeps a fixed number of worker threads alive. Tasks are placed in a queue and picked up by idle workers.

```mermaid
flowchart LR
    A["Client tasks"] --> B["Task queue"]
    B --> C["Worker thread 1"]
    B --> D["Worker thread 2"]
    B --> E["Worker thread N"]
    C --> F["Execute task"]
    D --> F
    E --> F
```

## When to Use

- When you have many short-lived tasks to execute.
- When you need to limit the number of concurrent tasks.
- When thread creation overhead is significant.
- When serving requests in a server or processing background jobs.

## When Not to Use

- When tasks are long-lived or tied to a dedicated resource.
- When one task per thread is simpler and the number of tasks is tiny.
- When tasks block each other and require independent pools; use separate pools or bulkheads.

## Pros

1. Reuses threads and reduces creation overhead.
2. Bounds concurrency and protects system resources.
3. Improves responsiveness for many small tasks.
4. Centralizes task scheduling and monitoring.

## Cons

1. Pool size tuning can be difficult.
2. A shared pool can be exhausted by slow tasks.
3. Shutdown and exception handling require care.
4. Deadlocks can occur if tasks wait on other tasks in the same pool.

## Structure

```mermaid
classDiagram
    class ThreadPool {
        -BlockingQueue tasks
        -List workers
        -boolean running
        +ThreadPool(int workerCount)
        +submit(Runnable task) void
        +shutdown() void
    }
    class Worker {
        +run() void
    }
    class Task {
        <<interface>>
        +run() void
    }
    class Client
    ThreadPool o-- Worker : manages
    ThreadPool o-- Task : queues
    Worker --> Task : executes
    Client --> ThreadPool : submits tasks
```

```mermaid
sequenceDiagram
    participant Client
    participant Pool as ThreadPool
    participant Queue as BlockingQueue
    participant Worker
    Client->>Pool: submit(task)
    Pool->>Queue: offer(task)
    Worker->>Queue: take()
    Queue-->>Worker: task
    Worker->>Worker: task.run()
    Worker-->>Pool: task completed
```

## Code Example (Java)

### Simplified Thread Pool

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.LinkedBlockingQueue;

public class ThreadPool {
    private final BlockingQueue<Runnable> tasks = new LinkedBlockingQueue<>();
    private final List<Thread> workers = new ArrayList<>();
    private volatile boolean running = true;

    public ThreadPool(int workerCount) {
        if (workerCount < 1) {
            throw new IllegalArgumentException("workerCount must be at least 1");
        }
        for (int i = 0; i < workerCount; i++) {
            Thread worker = new Thread(this::runWorker, "worker-" + i);
            workers.add(worker);
            worker.start();
        }
    }

    public void submit(Runnable task) {
        if (!running) {
            throw new IllegalStateException("Thread pool is shut down");
        }
        tasks.offer(task);
    }

    private void runWorker() {
        while (running) {
            try {
                Runnable task = tasks.take();
                task.run();
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                return;
            } catch (RuntimeException e) {
                System.err.println("Task failed: " + e.getMessage());
            }
        }
    }

    public void shutdown() {
        running = false;
        workers.forEach(Thread::interrupt);
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        ThreadPool pool = new ThreadPool(3);

        for (int i = 1; i <= 5; i++) {
            int taskId = i;
            pool.submit(() -> System.out.println(
                    "Task " + taskId + " on " + Thread.currentThread().getName()));
        }

        Thread.sleep(500);
        pool.shutdown();
    }
}
```

In production Java code, prefer `java.util.concurrent.ExecutorService` and `Executors.newFixedThreadPool(...)`, or a `ThreadPoolExecutor` with explicit queue and rejection policy.

## Related Patterns

- **Object Pool** is the general pattern that Thread Pool specializes for threads.
- **Producer-Consumer** describes the queue-decoupled model used by a thread pool.
- **Bulkhead** can be implemented with separate thread pools per dependency.
- **Active Object** decouples method invocation from execution using a queue and worker threads.
- **Future / Promise** is often used to represent results of asynchronous tasks submitted to a pool.
