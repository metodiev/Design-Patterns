# Reactor Pattern

> This pattern is a concurrency pattern, not one of the original Gang of Four (GoF) 23 patterns.

## Intent

Demultiplex concurrent I/O events and dispatch them synchronously to the matching event handlers from a single event loop.

## Problem

Handling thousands of connections with one blocking thread per connection consumes memory and causes excessive context switching. Polling sockets in application code is brittle, while blocking on one socket blocks all others.

Reactor waits on many channels through an operating system event demultiplexer, then invokes the appropriate handler for each ready event.

```mermaid
flowchart LR
    C1["Client 1"] --> S["Selector / event demultiplexer"]
    C2["Client 2"] --> S
    S -->|"ready events"| R["Reactor event loop"]
    R -->|"accept"| H1["Acceptor handler"]
    R -->|"read or write"| H2["Channel handler"]
    H1 --> C3["Open connection"]
```

## When to Use

- When a server must handle many concurrent connections efficiently.
- When event handlers are short and mostly non-blocking.
- When you need a single-threaded, easy-to-reason-about event loop.
- When building network servers, proxies, or event-driven middleware.

## When Not to Use

- When handlers perform slow blocking work, which stalls the whole event loop.
- When you need true parallel processing; combine with worker threads.
- When the I/O layer does not expose readiness events.

## Pros

1. Scales to many connections with few threads.
2. Avoids per-connection thread overhead and context switching.
3. Serializes event handling, simplifying shared state.
4. Provides a clear separation between demultiplexing and handling.

## Cons

1. Handlers must never block the event loop.
2. A single event loop cannot use multiple CPU cores directly.
3. Long handler logic can be hard to split and interrupt.
4. Debugging asynchronous call stacks is challenging.

## Structure

```mermaid
sequenceDiagram
    participant Reactor
    participant Selector
    participant Handler as EventHandler
    participant Ops as I/O Operations
    Reactor->>Selector: select()
    Selector-->>Reactor: ready selection keys
    Reactor->>Handler: handle(key)
    Handler->>Ops: non-blocking read or write
    Ops-->>Handler: data or status
    Handler-->>Reactor: return
```

## Code Example (Java)

```java
import java.io.IOException;
import java.net.InetSocketAddress;
import java.nio.ByteBuffer;
import java.nio.channels.*;
import java.util.Iterator;

public class ReactorServer {
    private final Selector selector;
    private final ServerSocketChannel server;

    public ReactorServer(int port) throws IOException {
        selector = Selector.open();
        server = ServerSocketChannel.open();
        server.bind(new InetSocketAddress(port));
        server.configureBlocking(false);
        server.register(selector, SelectionKey.OP_ACCEPT);
    }

    public void run() throws IOException {
        ByteBuffer buffer = ByteBuffer.allocate(128);
        while (true) {
            selector.select();
            Iterator<SelectionKey> keys = selector.selectedKeys().iterator();
            while (keys.hasNext()) {
                SelectionKey key = keys.next();
                keys.remove();
                if (key.isAcceptable()) {
                    SocketChannel client = server.accept();
                    client.configureBlocking(false);
                    client.register(selector, SelectionKey.OP_READ);
                } else if (key.isReadable()) {
                    SocketChannel client = (SocketChannel) key.channel();
                    buffer.clear();
                    int read = client.read(buffer);
                    if (read <= 0) {
                        key.cancel();
                        client.close();
                    } else {
                        buffer.flip();
                        client.write(buffer);
                    }
                }
            }
        }
    }

    public static void main(String[] args) throws IOException {
        new ReactorServer(8080).run();
    }
}
```

## Related Patterns

- **Proactor** is the asynchronous variant that dispatches completion events instead of readiness events.
- **Half-Sync/Half-Async** uses a Reactor-like asynchronous layer above queued synchronous workers.
- **Leader/Follower** pools threads that take turns waiting on the same event source.
- **Active Object** serializes method execution through a queue and scheduler.
- **Observer** is the conceptual root of event notification; Reactor adds I/O demultiplexing.
