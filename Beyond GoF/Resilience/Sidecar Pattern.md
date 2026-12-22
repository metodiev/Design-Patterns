# Sidecar Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Deploy auxiliary features, such as logging, monitoring, security, or proxying, in a separate process alongside the main application.

A sidecar runs in the same host or pod as the application and shares its lifecycle, network namespace, and resources. It offloads cross-cutting concerns without changing the application code.

## Problem

Applications need cross-cutting capabilities: logging, metrics, TLS, authentication, tracing, and configuration. Implementing these in every service duplicates code and couples business logic to infrastructure. Shared libraries help, but they tie services to a language or runtime and make upgrades costly.

## When to Use

- When cross-cutting concerns should be isolated from business logic.
- When services are written in multiple languages or runtimes.
- When ancillary processes need the same lifecycle as the application.
- On container platforms such as Kubernetes, where sidecars are well supported.

## When Not to Use

- When the overhead of an extra process per instance is too high.
- When the application cannot run alongside another process.
- When the concern is simple enough for a library.
- When latency-critical paths cannot afford an extra network hop.

## Pros

1. Separates cross-cutting concerns from application code.
2. Supports polyglot services with a single implementation.
3. Can be updated and scaled independently.
4. Reuses existing tooling such as proxies and agents.

## Cons

1. Adds resource overhead per application instance.
2. Increases operational complexity and deployment surface.
3. Adds network hops and potential latency.
4. Sidecar and application versions must be managed together.

## Structure

```mermaid
flowchart LR
    Client["Client"] -->|"request"| Sidecar
    subgraph Pod["Pod or host"]
        Sidecar["Sidecar: proxy and telemetry"]
        App["Application container"]
        Sidecar -->|"localhost"| App
        Sidecar -.-> Metrics["Metrics and logs"]
    end
    App --> Store["Data store"]
```

```mermaid
sequenceDiagram
    participant Client
    participant Sidecar
    participant App as Application
    participant Obs as ObservabilityBackend
    Client->>Sidecar: HTTPS request
    Sidecar->>Sidecar: authenticate and record metrics
    Sidecar->>App: forward request
    App-->>Sidecar: response
    Sidecar->>Obs: emit logs and traces
    Sidecar-->>Client: response
```

## Example (Conceptual)

A payment service runs a proxy sidecar in the same pod. All inbound and outbound traffic passes through the sidecar, which terminates TLS, enforces authorization, emits traces, and retries idempotent calls. The service contains only payment logic.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: orders-service
spec:
  containers:
    - name: app
      image: example/orders-service:1.0
    - name: sidecar-proxy
      image: example/service-mesh-proxy:2.3
```

## Related Patterns

- **Ambassador** is a specialized sidecar that acts as a proxy for remote calls.
- **Service Mesh** uses sidecars to provide traffic management and security.
- **Decorator** adds behavior around an object in-process; Sidecar does it out-of-process.
- **Proxy** forwards requests; a sidecar is often deployed as a proxy.
- **Strangler Fig** can use a sidecar or proxy to route traffic between old and new services.
- **Circuit Breaker** and **Service Registry** behavior can be provided by a sidecar.
