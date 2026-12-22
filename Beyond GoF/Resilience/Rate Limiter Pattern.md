# Rate Limiter Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Control the rate at which clients or operations are allowed to execute, protecting a service from overload and enforcing fair usage.

A rate limiter allows a request only when the caller has available quota, rejecting or delaying excess traffic.

## Problem

A service can be overwhelmed when request rates spike, whether from legitimate traffic, retries, or abuse. Without a limit, resources saturate, latency rises, and availability degrades for all users. Uncontrolled clients can consume more than their fair share and starve others.

## When to Use

- When protecting APIs, gateways, or shared services from bursts.
- When enforcing quotas per user, tenant, API key, or IP address.
- When downstream systems have a fixed capacity.
- When you need to prevent retry storms or abuse.

## When Not to Use

- When traffic is naturally bounded and capacity is ample.
- When legitimate bursts must all be served without rejection; consider queueing instead.
- When limits cannot be communicated to clients or tuned with monitoring.

## Pros

1. Protects capacity and keeps latency stable.
2. Enforces fair usage and quotas.
3. Rejects excess load quickly instead of degrading everyone.
4. Simple to apply at a gateway or proxy.

## Cons

1. Limit values must be chosen and tuned.
2. Legitimate bursts may be rejected.
3. Distributed rate limiting needs shared state.
4. Rejections must be handled gracefully by clients.

## Structure

```mermaid
classDiagram
    class Client
    class RateLimiter {
        -double capacity
        -double refillPerSecond
        -double tokens
        -long lastRefillNanos
        +tryAcquire() boolean
        -refill() void
    }
    class ApiGateway
    class Service
    Client --> ApiGateway : sends requests
    ApiGateway --> RateLimiter : checks quota
    ApiGateway --> Service : forwards allowed calls
```

```mermaid
sequenceDiagram
    participant Client
    participant Limiter as RateLimiter
    participant Service
    Client->>Limiter: tryAcquire()
    alt token available
        Limiter-->>Client: allowed
        Client->>Service: request
        Service-->>Client: 200 OK
    else no token available
        Limiter-->>Client: rejected
        Note over Client: Retry after delay or show error
    end
```

## Example (Java)

```java
public class TokenBucket {
    private final double capacity;
    private final double refillPerSecond;
    private double tokens;
    private long lastRefillNanos;

    public TokenBucket(double capacity, double refillPerSecond) {
        this.capacity = capacity;
        this.refillPerSecond = refillPerSecond;
        this.tokens = capacity;
        this.lastRefillNanos = System.nanoTime();
    }

    public synchronized boolean tryAcquire() {
        refill();
        if (tokens >= 1.0) {
            tokens -= 1.0;
            return true;
        }
        return false;
    }

    private void refill() {
        long now = System.nanoTime();
        double elapsedSeconds = (now - lastRefillNanos) / 1_000_000_000.0;
        tokens = Math.min(capacity, tokens + elapsedSeconds * refillPerSecond);
        lastRefillNanos = now;
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        TokenBucket limiter = new TokenBucket(3, 1);

        for (int i = 0; i < 5; i++) {
            String outcome = limiter.tryAcquire() ? "allowed" : "rejected";
            System.out.println("Request " + i + ": " + outcome);
        }
    }
}
```

Choose a token bucket for burst tolerance and a sliding window for stricter averages. In distributed systems, keep counters in a shared store or enforce limits at the API gateway.

## Related Patterns

- **Throttling** shapes load and resources at a system level; Rate Limiter caps request rate.
- **Bulkhead** limits concurrent requests; Rate Limiter limits requests over time.
- **Circuit Breaker** reacts to failures; Rate Limiter prevents overload.
- **Queue-Based Load Leveling** absorbs bursts instead of rejecting them.
- **Proxy** is a common place to enforce rate limits.
