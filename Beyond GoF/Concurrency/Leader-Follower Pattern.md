# Leader/Follower Pattern

> This pattern is a concurrency pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Share a single event source among a pool of threads where one leader waits for events, promotes a follower to leader when an event arrives, and then handles the event itself.

## Problem

A Reactor handles events on one thread, so concurrent event handling requires handing events off to workers. Spawning a thread per event is expensive, and a fixed worker pool needs additional queuing and handoff.

Leader/Follower keeps several threads waiting on the same event source. Exactly one thread is the leader; when an event arrives, it promotes another follower and processes the event on its own thread.

```mermaid
flowchart TB
    P["Thread pool"] --> L["Leader waits for event"]
    P --> F1["Follower 1"]
    P --> F2["Follower 2"]
    L -->|"event arrives"| E["Promote a follower to leader"]
    E --> H["Old leader handles event"]
    H -->|"handling complete"| P
```

## When to Use

- When many threads must wait on the same event source efficiently.
- When event handling is CPU-bound and benefits from parallelism.
- When you want to avoid a separate queue and handoff to worker threads.
- When building high-performance I/O servers or middleware.

## When Not to Use

- When event handling is short and a single Reactor thread suffices.
- When implementation complexity outweighs performance gains.
- When you need strict fairness or bounded latency guarantees.

## Pros

1. Avoids thread creation overhead by reusing a pool.
2. Avoids the latency of handing events to another thread.
3. Events execute in parallel across the pool.
4. Uses CPU caches better than producer-worker handoffs.

## Cons

1. Complex synchronization with state transitions and handoffs.
2. Risk of deadlock or missed events if transition logic is wrong.
3. Difficult to debug and test.
4. Requires careful handling of signals and interruptions.

## Structure

```mermaid
sequenceDiagram
    participant Pool as ThreadPool
    participant Leader
    participant Follower
    participant Source as HandleSet
    Pool->>Leader: promote
    Leader->>Source: wait for event
    Follower->>Pool: join as follower
    Source-->>Leader: event
    Leader->>Pool: promote next follower
    Pool->>Follower: become leader
    Leader->>Leader: handleEvent(event)
    Leader->>Pool: rejoin as follower
```

## Code Example (Java)

```java
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public class LeaderFollower {
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition leaderAvailable = lock.newCondition();
    private boolean leaderActive = false;

    public void run() {
        while (!Thread.currentThread().isInterrupted()) {
            becomeLeader();
            try {
                handleEvent(waitForEvent());
            } finally {
                stepDown();
            }
        }
    }

    private void becomeLeader() {
        lock.lock();
        try {
            while (leaderActive) {
                leaderAvailable.await();
            }
            leaderActive = true;
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        } finally {
            lock.unlock();
        }
    }

    private void stepDown() {
        lock.lock();
        try {
            leaderActive = false;
            leaderAvailable.signal();
        } finally {
            lock.unlock();
        }
    }

    private String waitForEvent() {
        return "event-" + System.nanoTime();
    }

    private void handleEvent(String event) {
        System.out.println(Thread.currentThread().getName() + " handled " + event);
    }

    public static void main(String[] args) {
        LeaderFollower pool = new LeaderFollower();
        for (int i = 0; i < 3; i++) {
            Thread thread = new Thread(pool::run, "worker-" + i);
            thread.setDaemon(true);
            thread.start();
        }
    }
}
```

## Related Patterns

- **Reactor** handles events on a single thread; Leader/Follower pools threads on one source.
- **Half-Sync/Half-Async** separates event handling from blocking processing.
- **Thread Pool** supplies the reusable threads used by the pool.
- **Active Object** serializes method execution instead of sharing a handle set.
- **Producer-Consumer** decouples stages through a queue, while Leader/Follower has no queue.
