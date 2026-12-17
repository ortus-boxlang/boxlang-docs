---
description: The exceptions sockets throw and how to handle them
icon: triangle-exclamation
---

# ⚠️ Socket Errors

{% hint style="info" %}
Sockets were added in **BoxLang 1.21.0**. Earlier versions do not have `socketNew()`.
{% endhint %}

Sockets throw two exception types.

| Type | When |
| :--- | :--- |
| `BoxSocketException` | A call in the wrong state, a failed connect, bind, read or write, a closed socket, a TLS failure, a bad option. |
| `BoxSocketTimeoutException` | A call that waits ran out of time. |

`BoxSocketException` extends `BoxIOException`, and `BoxSocketTimeoutException` extends `BoxSocketException`. A `catch` for a parent type also catches the child.

```js
try {
    line = client.readLine( 2000 )
} catch ( BoxSocketTimeoutException e ) {
    println( "no data for 2 seconds" )
} catch ( BoxSocketException e ) {
    println( "the socket failed: " & e.message )
}
```

## Common Cases

| You did | You get |
| :--- | :--- |
| `socketNew( "carrier-pigeon" )` | `BoxSocketException`: unknown type |
| `socketNew( "tcp", { colour: "red" } )` | `BoxSocketException`: unknown option |
| `socketNew( "tcp", { timeout: -1 } )` | `BoxSocketException` |
| `socketNew( "udp", { tls: true } )` | `BoxSocketException`: `tls` is for `tcp` only |
| `listen()` before `bind()` | `BoxSocketException` |
| `accept()` on a socket that does not listen | `BoxSocketException` |
| `readLine()` or `write()` before `connect()` | `BoxSocketException` |
| `connect()` to a port nobody listens on | `BoxSocketException`: connection refused |
| `bind()` to a port in use | `BoxSocketException`, when you bind or listen |
| `readLine( 100 )` and nothing arrives | `BoxSocketTimeoutException` |
| `close()` from another thread while a call waits | the waiting call throws `BoxSocketException` |
| any call on a closed socket | `BoxSocketException` |
| a certificate that is not trusted, or not valid for the host | `BoxSocketException`: the TLS handshake failed |

## Errors in Handlers

Errors in [handlers](README.md#handlers) cannot be thrown to your script, because no script is waiting. Instead:

| What failed | What happens |
| :--- | :--- |
| A handler threw | The error is logged to `socket.log` and passed to `onError( error, socket )`. Reading goes on. |
| A handler threw and there is no `onError` | The error is logged and the socket is closed. |
| A read failed (the connection broke) | The error is logged and passed to `onError`, then the socket is closed and `onClose` runs. |
| `onError` itself threw | The error is logged and the socket is closed. |

```js
socketNew( "tcp" ).connect( "10.0.0.7", 9100 )
    .onError( ( error, socket ) => println( "device: " & error.message ) )
    .onClose( ( socket ) => println( "device closed" ) )
    .onLine( ( line ) => handle( line ) )
```

Calling `readLine()`, `read()`, `receive()` or `accept()` on a socket that has handlers throws a `BoxSocketException`.

## Patterns

### Stop a server loop

```js
while ( server.isOpen() ) {
    try {
        handle( server.accept() )
    } catch ( BoxSocketException e ) {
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
    } catch ( BoxSocketTimeoutException e ) {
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
