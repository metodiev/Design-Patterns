# Throttling Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Control the consumption of resources by an application, tenant, or service so the system remains responsive under peak load.

Throttling adjusts the workload the system accepts by queuing, limiting, or degrading non-essential work when demand approaches capacity.

## Problem

Demand can exceed capacity during peaks. If the system serves every request at full fidelity, latency grows, queues back up, and critical work fails. Scaling out is not always immediate or cost-effective.

Throttling protects the system by deciding what work to accept, delay, or drop as load rises.

## When to Use

- When demand spikes above provisioned capacity.
- When some workloads are less important than others.
- When you need to keep critical functions responsive during peak load.
- When the system must degrade gracefully rather than fail completely.

## When Not to Use

- When all requests are equally critical and none may be delayed or dropped.
- When capacity can scale elastically and instantly to meet demand.
- When overload is rare and monitoring with alerts suffices.

## Pros

1. Keeps the system responsive under peak load.
2. Allows graceful degradation instead of total failure.
3. Protects shared resources for critical operations.
4. Supports cost control by avoiding over-provisioning.

## Cons

1. Lower-priority requests may be delayed or rejected.
2. Throttling policies add configuration and complexity.
3. Poorly chosen thresholds degrade user experience.
4. Clients must understand and handle throttling responses.

## Structure

```mermaid
flowchart TD
    R["Incoming requests"] --> P{"Throttling policy"}
    P -->|"Within capacity"| A["Serve at full fidelity"]
    P -->|"Above soft limit"| Q["Queue or delay"]
    P -->|"Above hard limit"| D["Degrade non-essential features"]
    P -->|"Capacity exhausted"| X["Reject with retry hint"]
    Q --> S["Processor"]
    A --> S
    D --> S
```

```mermaid
sequenceDiagram
    participant Client
    participant Throttle as ThrottlingPolicy
    participant Service
    Client->>Throttle: request()
    Throttle->>Throttle: evaluate load level
    alt load is normal
        Throttle->>Service: process(request)
        Service-->>Client: full response
    else load is high
        Throttle->>Service: process(essential work only)
        Service-->>Client: reduced response
    else capacity exhausted
        Throttle-->>Client: 429 Too Many Requests
    end
```

## Example (Java)

```java
import java.util.function.Supplier;

public class ThrottlingPolicy {
    public enum Level {
        NORMAL, HIGH, CRITICAL
    }

    private final int softLimit;
    private final int hardLimit;
    private int inFlight;

    public ThrottlingPolicy(int softLimit, int hardLimit) {
        this.softLimit = softLimit;
        this.hardLimit = hardLimit;
    }

    public synchronized Level currentLevel() {
        if (inFlight >= hardLimit) {
            return Level.CRITICAL;
        }
        if (inFlight >= softLimit) {
            return Level.HIGH;
        }
        return Level.NORMAL;
    }

    public <T> T handle(Supplier<T> full, Supplier<T> degraded) {
        Level level = currentLevel();
        if (level == Level.CRITICAL) {
            throw new IllegalStateException("Rejected: capacity exhausted");
        }
        inFlight++;
        try {
            return level == Level.HIGH ? degraded.get() : full.get();
        } finally {
            inFlight--;
        }
    }
}
```

Define levels such as normal, throttled, and critical, and expose clear signals to clients. Combine throttling with monitoring and autoscaling so limits follow real capacity.

## Related Patterns

- **Rate Limiter** caps request rate; Throttling adjusts behavior and resources based on load.
- **Bulkhead** isolates capacity so one workload can be throttled without affecting others.
- **Circuit Breaker** stops calls to failing dependencies; Throttling manages overload.
- **Queue-Based Load Leveling** queues excess work instead of rejecting it.
- **Fallback** supplies degraded responses when full service is throttled.
