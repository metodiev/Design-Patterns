# Proactor Pattern

> This pattern is a concurrency pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Decouple event completion from event handling by initiating asynchronous operations and dispatching completion callbacks once the operating system or an I/O layer finishes them.

## Problem

In a synchronous Reactor, I/O runs on the event loop thread, so a slow operation stalls every other event. A Proactor starts an asynchronous operation immediately, returns to the event loop, and later invokes the matching completion handler when the operation finishes.

```mermaid
flowchart LR
    C["Client request"] --> P["Proactor"]
    P -->|"initiate async operation"| IO["OS / async I/O layer"]
    P -->|"returns immediately"| C
    IO -->|"completion event"| D["Proactor completion dispatcher"]
    D --> H1["Read completion handler"]
    D --> H2["Write completion handler"]
```

## When to Use

- When I/O operations are long-running and should not block the event loop.
- When the platform provides asynchronous I/O, such as Java NIO.2 or completion ports.
- When high throughput requires overlapping many pending operations.

## When Not to Use

- When the platform lacks reliable asynchronous I/O support.
- When simple blocking calls or a Reactor with worker threads suffice.
- When callbacks make control flow too hard to maintain.

## Pros

1. Keeps the event loop responsive while I/O is in flight.
2. Overlaps many operations without dedicating a thread to each.
3. Separates operation initiation from result handling cleanly.

## Cons

1. Completion callbacks split logic across methods, hurting readability.
2. Error handling and resource cleanup are more complex.
3. Debugging asynchronous flows is difficult.

## Structure

```mermaid
sequenceDiagram
    participant Client
    participant Proactor
    participant IO as Async I/O Layer
    participant Handler as CompletionHandler
    Client->>Proactor: scheduleRead(channel, handler)
    Proactor->>IO: initiate asynchronous read
    Proactor-->>Client: returns immediately
    IO-->>Proactor: completion event
    Proactor->>Handler: completed(op, result)
    Handler->>Handler: process result
```

## Code Example (Java)

```java
import java.io.IOException;
import java.net.InetSocketAddress;
import java.nio.ByteBuffer;
import java.nio.channels.*;

public class ProactorEcho {
    private final AsynchronousServerSocketChannel server;

    public ProactorEcho(int port) throws IOException {
        server = AsynchronousServerSocketChannel.open();
        server.bind(new InetSocketAddress(port));
    }

    public void start() {
        server.accept(null, new CompletionHandler<AsynchronousSocketChannel, Void>() {
            public void completed(AsynchronousSocketChannel client, Void attachment) {
                server.accept(null, this);
                read(client);
            }

            public void failed(Throwable exc, Void attachment) {
                System.err.println("Accept failed: " + exc.getMessage());
            }
        });
    }

    private void read(AsynchronousSocketChannel client) {
        ByteBuffer buffer = ByteBuffer.allocate(128);
        client.read(buffer, buffer, new CompletionHandler<Integer, ByteBuffer>() {
            public void completed(Integer bytesRead, ByteBuffer buf) {
                if (bytesRead <= 0) {
                    close(client);
                    return;
                }
                buf.flip();
                client.write(buf, buf, new CompletionHandler<Integer, ByteBuffer>() {
                    public void completed(Integer written, ByteBuffer b) {
                        read(client);
                    }

                    public void failed(Throwable exc, ByteBuffer b) {
                        close(client);
                    }
                });
            }

            public void failed(Throwable exc, ByteBuffer buf) {
                close(client);
            }
        });
    }

    private void close(AsynchronousSocketChannel client) {
        try {
            client.close();
        } catch (IOException ignored) {
        }
    }

    public static void main(String[] args) throws IOException {
        new ProactorEcho(8080).start();
    }
}

```

## Related Patterns

- **Reactor** dispatches readiness events; Proactor dispatches completion events.
- **Half-Sync/Half-Async** layers asynchronous I/O over synchronous processing.
- **Active Object** also separates invocation from execution using queued requests.
- **Future / Promise** represents the outcome of an asynchronous operation.

