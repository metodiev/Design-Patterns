# Leader Election Pattern

> This pattern is a distributed coordination pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Elect one node among a group of competing peers to perform singleton responsibilities, and automatically elect a new leader when the current one fails.

## Problem

Services are often replicated for availability, but some tasks must run on exactly one node at a time, such as scheduling jobs or writing to a shared resource. Replicas must agree on which node is active and detect failure without two nodes acting as leader at once. A simple health check cannot safely handle network partitions, slow nodes, or rapid failover.

## When to Use

- When a replicated service has singleton responsibilities.
- When automatic failover is required after the leader crashes.
- When a coordinator is needed for sharded work or lock management.
- When no managed external singleton or scheduler is available.

## When Not to Use

- When every instance can safely perform the work independently.
- When the workload can be partitioned with a single owner per partition instead.
- When the team cannot operate a consensus system and cannot tolerate its complexity.

## Pros

1. Provides high availability for singleton work.
2. Fails over automatically when the leader becomes unavailable.
3. Clear ownership with a term that orders leadership changes.

## Cons

1. Consensus and leases add a system dependency and complexity.
2. A brief period without a leader occurs during failover.
3. Network partitions can cause false failures; old leaders must step down.
4. Misconfigured heartbeats or leases can cause split-brain.

## Structure

```mermaid
classDiagram
    class ElectionService {
        <<interface>>
        +campaign(long term) boolean
        +heartbeat(long term) boolean
        +isLeader() boolean
    }
    class RaftElectionService {
        -Node localNode
        -CoordinatorClient coordinator
    }
    class CoordinatorClient {
        <<interface>>
        +requestLease(Node node, long term) boolean
        +watchLeader() Node
    }
    class Node {
        +String nodeId
    }
    ElectionService <|.. RaftElectionService
    RaftElectionService --> CoordinatorClient : uses
    RaftElectionService ..> Node
```

```mermaid
stateDiagram-v2
    state "Follower" as Follower
    state "Candidate" as Candidate
    state "Leader" as Leader
    [*] --> Follower
    Follower --> Candidate : election timeout
    Candidate --> Leader : majority of votes
    Candidate --> Follower : leader discovered
    Leader --> Follower : lease lost
```

## Example (Java)

```java
public interface ElectionService {
    boolean campaign(long term);
    boolean heartbeat(long term);
    boolean isLeader();
}

public class LeaderOnlyJob {
    private final ElectionService election;
    private final long term;

    public LeaderOnlyJob(ElectionService election, long term) {
        this.election = election;
        this.term = term;
    }

    public void tick() {
        if (!election.isLeader()) {
            election.campaign(term);
            return;
        }
        if (!election.heartbeat(term)) {
            return;
        }
        System.out.println("Running singleton work as leader");
    }
}
```

The following sequence shows failover from one node to another:

```mermaid
sequenceDiagram
    participant A as Node A
    participant C as Coordinator
    participant B as Node B
    participant Work as Singleton Work
    A->>C: campaign(node A, term 4)
    C-->>A: leader lease term 4
    A->>Work: start singleton ownership
    loop every 3 seconds
        A->>C: heartbeat(node A, term 4)
    end
    A--xC: crash or lease expires
    B->>C: campaign(node B, term 5)
    C-->>B: leader lease term 5
    B->>Work: start singleton ownership
    Note over A,B: Node A must stop when it observes term 5 before touching shared state
```

Real implementations use a consensus store such as etcd, ZooKeeper, or Consul, with a term or fencing token protecting shared state from stale leaders.

## Related Patterns

- **Distributed Lock** is the underlying primitive for many election algorithms.
- **Idempotent Consumer** limits damage if duplicate work occurs during a leadership transition.
- **Saga** and **Process Manager** coordinators can run in leader-only mode for high availability.
