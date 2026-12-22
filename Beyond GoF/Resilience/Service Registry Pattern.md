# Service Registry Pattern

> This pattern is a resilience pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Maintain a central directory of available service instances so clients can discover and connect to them dynamically.

A service registry stores service names and instance locations. Instances register on startup and deregister on shutdown, often with health checks. Clients query the registry or keep a local cache of its entries.

## Problem

In a dynamic environment, service instances start, stop, and move frequently. Hard-coded addresses break when instances change. Load balancing across instances requires knowing which instances are currently healthy.

A registry decouples clients from fixed addresses and provides a source of truth for discovery.

## When to Use

- When services scale dynamically and instance addresses change.
- When clients must discover services without static configuration.
- When you need health-aware routing across instances.
- In microservice architectures with many services.

## When Not to Use

- When the deployment is static and addresses rarely change.
- When a platform already provides discovery, such as Kubernetes DNS.
- When the latency or complexity of a central registry is unjustified.

## Pros

1. Removes hard-coded service addresses.
2. Supports dynamic scaling and rolling deployments.
3. Can integrate health checks to route around unhealthy instances.
4. Enables client-side load balancing.

## Cons

1. The registry becomes a critical infrastructure component.
2. Registries must be highly available and consistent.
3. Stale entries can route traffic to dead instances.
4. Adds operational complexity and another moving part.

## Structure

```mermaid
flowchart LR
    S1["Service A instance 1"] -->|"register heartbeat"| Registry["Service Registry"]
    S2["Service A instance 2"] -->|"register heartbeat"| Registry
    Registry -->|"health check"| S1
    Registry -->|"health check"| S2
    Client["Client"] -->|"discover Service A"| Registry
    Registry -->|"healthy instances"| Client
    Client -->|"call"| S1
```

```mermaid
sequenceDiagram
    participant Instance as ServiceInstance
    participant Registry
    participant Client
    Instance->>Registry: register(name, address, ttl)
    Registry-->>Instance: registered
    loop heartbeat
        Instance->>Registry: renew(name, address)
    end
    Client->>Registry: lookup(name)
    Registry-->>Client: healthy instance addresses
    Client->>Instance: request()
    Instance-->>Client: response
```

## Example (Java)

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class ServiceRegistry {
    private final Map<String, List<String>> services = new HashMap<>();

    public synchronized void register(String name, String address) {
        services.computeIfAbsent(name, key -> new ArrayList<>()).add(address);
    }

    public synchronized void deregister(String name, String address) {
        List<String> instances = services.get(name);
        if (instances != null) {
            instances.remove(address);
        }
    }

    public synchronized List<String> lookup(String name) {
        return List.copyOf(services.getOrDefault(name, List.of()));
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {
        ServiceRegistry registry = new ServiceRegistry();
        registry.register("orders", "10.0.0.1:8080");
        registry.register("orders", "10.0.0.2:8080");

        System.out.println(registry.lookup("orders"));
        registry.deregister("orders", "10.0.0.1:8080");
        System.out.println(registry.lookup("orders"));
    }
}
```

Real registries such as Consul, etcd, Eureka, or Kubernetes services add health checks, TTLs, and replication. Clients should cache lookup results to avoid querying the registry on every call and handle stale entries safely.

## Related Patterns

- **Client-Side Discovery** and **Server-Side Discovery** are common variants of this pattern.
- **Load Balancing** uses registry data to distribute requests.
- **Circuit Breaker** can avoid unhealthy instances discovered through the registry.
- **Sidecar** and **Ambassador** can offload discovery from clients.
- **Retry** helps when a stale registry entry points to a dead instance.
