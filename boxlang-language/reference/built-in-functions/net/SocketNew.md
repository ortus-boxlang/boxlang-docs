# Function: `SocketNew`

Creates a fluent socket: `unix`, `tcp` or `udp`, with optional TLS for `tcp`.

Added in BoxLang 1.21.0.

## Method Signature

```
SocketNew( type=[any], options=[struct] )
```

### Arguments

| Argument | Type | Required | Description | Default |
|----------|------|----------|-------------|---------|
| `type` | `any` | `true` | `"unix"`, `"tcp"` or `"udp"`, or a struct that holds the `type` and the options together. | |
| `options` | `struct` | `false` | `tls` (`tcp` only: `true` or a struct), `charset` (default `UTF-8`) and `timeout` (milliseconds, default `0` for no limit). Not allowed when the first argument is a struct. | |

An unknown type or option throws a `BoxSocketException`.

## Handlers

The socket that `socketNew()` returns can call functions instead of making you wait. Handlers run on a thread of their own for each socket.

| Method | The function is called with |
|--------|-----------------------------|
| `listen( fn )`, `onAccept( fn )` | The client socket, for each client |
| `onOpen( fn )` | The socket, once when the loop starts |
| `onLine( fn )`, `onData( fn )`, `onDatagram( fn )` | The line, bytes or datagram struct, then the socket |
| `onError( fn )` | The error, then the socket |
| `onClose( fn )` | The socket, once when it closes |

See [Handlers](../../../../boxlang-framework/sockets/README.md#handlers). Events are written to the `socket` logger.

## Examples

### A TCP server and client

```java
server = socketNew( "tcp" ).bind( "127.0.0.1", 0 ).listen()
port = server.address().port

reply = asyncRun( () => {
    var peer = server.accept( 5000 )
    peer.writeLine( "echo: " & peer.readLine( 5000 ) )
    peer.close()
} )

client = socketNew( "tcp" ).connect( "127.0.0.1", port )
println( client.writeLine( "ping" ).readLine( 5000 ) )
client.close()
reply.get( 5000 )
server.close()
```

Result: `echo: ping`

### The struct shortcut

```java
socket = socketNew( { type: "tcp", tls: true, timeout: 5000 } )
```

## Related

  * [Sockets](../../../../boxlang-framework/sockets/README.md)
  * [TLS](../../../../boxlang-framework/sockets/tls.md)
  * [Socket Object Reference](../../../../boxlang-framework/sockets/socket-object.md)
  * [HTTP](./HTTP.md)
