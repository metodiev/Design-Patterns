# Ambassador Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Provide a helper service that sends network requests on behalf of a consumer, adding cross-cutting behavior such as retries, circuit breaking, and monitoring without changing the consumer.

An ambassador is a remote proxy deployed alongside the client. From the consumer's view, it is the remote service; in reality, it forwards calls and applies resilience and observability policies.

## Problem

A client that calls remote services must handle timeouts, retries, circuit breaking, authentication, and monitoring. Implementing this in each client or library duplicates logic, creates language lock-in, and makes policy updates slow.

An ambassador offloads those concerns into a dedicated, language-independent process that the client calls locally.

## When to Use

- When a consumer needs consistent retry, timeout, or circuit-breaker behavior.
- When clients are written in multiple languages.
- When cross-cutting capabilities must change without redeploying clients.
- When you want to centralize connection management and telemetry.

## When Not to Use

- When latency-critical calls cannot afford an extra hop.
- When a simple library suffices.
- When the infrastructure cannot run an auxiliary service.
- When the consumer needs direct control over network details.

## Pros

1. Separates networking concerns from client code.
2. Applies consistent policies across clients and languages.
3. Can be upgraded independently of the client.
4. Supports resilience features such as retries and circuit breaking.

## Cons

1. Adds an extra hop and latency.
2. Adds operational and deployment overhead.
3. Failure of the ambassador affects the client.
4. Requires capacity planning for the proxy tier.

## Structure

```mermaid
flowchart LR
    Client["Client application"] -->|"local call"| Ambassador["Ambassador proxy"]
    Ambassador -->|"retry, timeout, auth"| ServiceA["Service A"]
    Ambassador -->|"circuit breaker"| ServiceB["Service B"]
    Ambassador -.-> Monitor["Monitoring and logs"]
```

```mermaid
sequenceDiagram
    participant Client
    participant Amb as Ambassador
    participant Service as RemoteService
    Client->>Amb: request()
    Amb->>Amb: apply timeout and auth
    Amb->>Service: call()
    alt call succeeds
        Service-->>Amb: response
        Amb-->>Client: response
    else call fails and retry is allowed
        Service-->>Amb: error
        Amb->>Service: retry()
        Service-->>Amb: response
        Amb-->>Client: response
    end
```

## Example (Java)

```java
import java.util.function.Supplier;

public class Ambassador {
    private final int maxAttempts;

    public Ambassador(int maxAttempts) {
        this.maxAttempts = maxAttempts;
    }

    public <T> T call(Supplier<T> remoteCall) {
        RuntimeException lastError = null;
        for (int attempt = 1; attempt <= maxAttempts; attempt++) {
            try {
                System.out.println("Attempt " + attempt);
                return remoteCall.get();
            } catch (RuntimeException e) {
                lastError = e;
            }
        }
        throw lastError;
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        Ambassador ambassador = new Ambassador(2);
        String result = ambassador.call(() -> "response from service");
        System.out.println(result);
    }
}
```

In practice an ambassador is often implemented with a proxy such as Envoy, HAProxy, or a service mesh sidecar rather than custom code. It centralizes retries, timeouts, circuit breaking, TLS, and telemetry for outbound calls.

## Related Patterns

- **Sidecar** is the general deployment pattern; Ambassador is a sidecar specialized for outgoing calls.
- **Proxy** is the underlying mechanism of an ambassador.
- **Retry**, **Circuit Breaker**, and **Timeout** are policies an ambassador commonly applies.
- **Service Registry** helps an ambassador discover the remote services it calls.
- **Service Mesh** provides ambassador behavior across many services.
