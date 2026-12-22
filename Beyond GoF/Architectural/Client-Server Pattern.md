# Client-Server Pattern

> This pattern is an architectural pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Partition a system into **clients** that request services and **servers** that provide them. Clients initiate communication, while servers listen for requests, process them, and return responses.

## Problem

In peer-to-peer or tightly coupled designs, every component must know about the others, and shared resources are difficult to protect and coordinate. Clients also vary widely in capability, while data and business rules must be centralized and controlled.

Client-Server separates the requester from the provider and defines a clear contract between them.

## When to Use

- When multiple clients need access to shared data or services.
- When you want to centralize business rules or resource management.
- When clients have limited resources and rely on a more capable server.
- When security and access control should be enforced in one place.

## When Not to Use

- When nodes must operate fully offline and peer-to-peer.
- When the server is a single point of failure or bottleneck that cannot be mitigated.
- When real-time peer collaboration requires direct node-to-node communication.
- When the added network dependency is unacceptable.

## Pros

1. Clear separation between presentation and service logic.
2. Centralized data and access control.
3. Clients can be added or changed independently.
4. Servers can scale horizontally behind load balancers.
5. Well-understood request/response interaction model.

## Cons

1. The server is a potential single point of failure and bottleneck.
2. Network latency and failures affect every interaction.
3. Server upgrades must consider client compatibility.
4. Clients become dependent on server availability.

## Structure

```mermaid
flowchart LR
    C1["Desktop Client"] -->|"request"| S["Server"]
    C2["Mobile Client"] -->|"request"| S
    C3["Web Client"] -->|"request"| S
    S --> DB[("Data Store")]
    S -.->|"response"| C1
    S -.->|"response"| C2
    S -.->|"response"| C3
```

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Store as Data Store
    Client->>Server: GET /accounts/42
    Server->>Store: find account 42
    Store-->>Server: account record
    Server-->>Client: 200 OK with account JSON
```

## Example (Java)

```java
public interface AccountService {
    String getAccount(String id);
}
```

```java
public class Server {
    private final AccountService service;

    public Server(AccountService service) {
        this.service = service;
    }

    public String handleRequest(String request) {
        if (request.startsWith("GET /accounts/")) {
            String id = request.substring("GET /accounts/".length());
            return "200 OK: " + service.getAccount(id);
        }
        return "404 Not Found";
    }
}
```

```java
public class Client {
    private final Server server;

    public Client(Server server) {
        this.server = server;
    }

    public String fetchAccount(String id) {
        return server.handleRequest("GET /accounts/" + id);
    }
}
```

## Related Patterns

- **MVC** and **Backends for Frontends** often structure the client and server sides.
- **Broker** extends client-server by mediating access to multiple servers.
- **Microservices** apply the model to independently deployable services.
- **Facade** and **Proxy** simplify or control client access to the server.
- **Observer** can push server-side updates to clients when appropriate.
- **Layered Architecture** organizes the internal structure of the server.
