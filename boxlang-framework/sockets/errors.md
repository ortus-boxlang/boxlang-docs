---
description: The exceptions sockets throw and how to handle them
icon: triangle-exclamation
---

# ⚠️ Socket Errors

Sockets throw two exception types.

| Type | When |
| :--- | :--- |
| `SocketException` | A call in the wrong state, a failed connect, bind, read or write, a closed socket, a TLS failure, a bad option. |
| `SocketTimeoutException` | A call that waits ran out of time. |

```js
try {
    line = client.readLine( 2000 )
} catch ( SocketTimeoutException e ) {
    println( "no data for 2 seconds" )
} catch ( SocketException e ) {
    println( "the socket failed: " & e.message )
}
```

## Common Cases

| You did | You get |
| :--- | :--- |
| `socketNew( "carrier-pigeon" )` | `SocketException`: unknown type |
| `socketNew( "tcp", { colour: "red" } )` | `SocketException`: unknown option |
| `socketNew( "tcp", { timeout: -1 } )` | `SocketException` |
| `socketNew( "udp", { tls: true } )` | `SocketException`: `tls` is for `tcp` only |
| `listen()` before `bind()` | `SocketException` |
| `accept()` on a socket that does not listen | `SocketException` |
| `readLine()` or `write()` before `connect()` | `SocketException` |
| `connect()` to a port nobody listens on | `SocketException`: connection refused |
| `bind()` to a port in use | `SocketException`, when you bind or listen |
| `readLine( 100 )` and nothing arrives | `SocketTimeoutException` |
| `close()` from another thread while a call waits | the waiting call throws `SocketException` |
| any call on a closed socket | `SocketException` |
| a certificate that is not trusted, or not valid for the host | `SocketException`: the TLS handshake failed |

## Patterns

### Stop a server loop

```js
while ( server.isOpen() ) {
    try {
        handle( server.accept() )
    } catch ( SocketException e ) {
        break
    }
}
```

### Retry after a timeout

A timeout leaves the connection usable, so you can wait again:

```js
attempts = 0
line = null
while ( isNull( line ) && attempts < 3 ) {
    try {
        line = client.readLine( 1000 )
    } catch ( SocketTimeoutException e ) {
        attempts++
    }
}
```

### Always close

```js
client = socketNew( "tcp" ).connect( "127.0.0.1", 8080 )
try {
    client.writeLine( "ping" )
    result = client.readLine( 5000 )
} finally {
    client.close()
}
```
