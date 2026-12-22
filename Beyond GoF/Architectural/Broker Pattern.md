# Broker Pattern

> This pattern is an architectural pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Decouple clients from servers by introducing a **broker** that mediates communication. The broker locates the right server, forwards requests, translates between client and server protocols, and returns results. Clients never interact with servers directly.

## Problem

When many clients must reach many servers, each client needs to know server locations, protocols, and interfaces. Adding or removing servers breaks clients, and heterogeneous systems require protocol translation. Direct client-server connections create a fragile, tightly coupled topology.

A broker centralizes discovery, routing, and translation so clients and servers can evolve independently.

## When to Use

- When clients must access many services with changing locations or protocols.
- When several servers provide the same service and clients need load balancing or failover.
- When heterogeneous protocols must interoperate.
- When you want to decouple presentation from business logic across a distributed system.

## When Not to Use

- When there is only a single client and server with a stable contract.
- When the broker would become an unmanageable bottleneck or single point of failure.
- When the lowest possible latency is required and mediation overhead is unacceptable.
- When simple direct communication with a clear contract is sufficient.

## Pros

1. Decouples clients from servers and their locations.
2. Centralizes discovery, routing, and protocol translation.
3. Supports failover and load balancing across servers.
4. New servers can be added without changing clients.
5. Provides a clear point for logging, security, and monitoring.

## Cons

1. The broker can become a bottleneck or single point of failure.
2. Adds an extra network hop and latency.
3. Can be complex to design and scale.
4. The broker itself may be difficult to test.

## Structure

```mermaid
flowchart LR
    C1["Client A"] --> B["Broker"]
    C2["Client B"] --> B
    B -->|"locate and forward"| S1["Server 1"]
    B -->|"locate and forward"| S2["Server 2"]
    B --> R["Registry"]
```

```mermaid
sequenceDiagram
    participant Client
    participant Broker
    participant Registry
    participant Server as Server
    Client->>Broker: request(service, data)
    Broker->>Registry: lookup(service)
    Registry-->>Broker: server address
    Broker->>Server: forward request
    Server-->>Broker: result
    Broker-->>Client: translated response
```

## Example (Java)

```java
public interface Service {
    String execute(String request);
}
```

```java
public class Server implements Service {
    @Override
    public String execute(String request) {
        return "Processed: " + request;
    }
}
```

```java
import java.util.*;

public class Broker {
    private final Map<String, List<Service>> registry = new HashMap<>();

    public void register(String serviceName, Service service) {
        registry.computeIfAbsent(serviceName, k -> new ArrayList<>()).add(service);
    }

    public String forward(String serviceName, String request) {
        List<Service> services = registry.get(serviceName);
        if (services == null || services.isEmpty()) {
            throw new IllegalStateException("No server for " + serviceName);
        }
        Service service = services.get(Math.floorMod(request.hashCode(), services.size()));
        return service.execute(request);
    }
}
```

## Related Patterns

- **Client-Server** is the base model that the broker mediates.
- **Event-Driven Architecture** and **Publish-Subscribe** use brokers for message routing.
- **Mediator** centralizes communication between objects; the broker applies the idea across distributed systems.
- **Service Discovery** provides the registry that the broker consults.
- **Proxy** controls access to an individual server, while the broker routes across many.
- **Adapter** assists with protocol translation between clients and servers.
