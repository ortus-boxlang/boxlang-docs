---
description: Unix, TCP and UDP sockets with TLS, through one fluent API that works on BoxLang and MatchBox
icon: plug
---

# 🔌 Sockets

{% hint style="info" %}
Sockets were added in **BoxLang 1.21.0**. Earlier versions do not have `socketNew()`.
{% endhint %}

`socketNew()` creates a **fluent socket** for **Unix domain**, **TCP** and **UDP** communication, with **TLS** for TCP. A server or a client is one expression, a blocking call blocks only the thread that made it, and the same code runs on the BoxLang JVM and on [MatchBox](../matchbox/README.md).

{% hint style="info" %}
Before `socketNew()`, a socket meant Java NIO through `createObject( "java", ... )`: seven classes for a line protocol, no timeouts on Unix sockets, and a hand-built `SSLContext` for TLS. None of that runs on MatchBox.
{% endhint %}

## 🚀 Quick Start

### A TCP echo server

```js
server = socketNew( "tcp" ).bind( "127.0.0.1", 8080 ).listen()
println( "listening on #server.address().host#:#server.address().port#" )

client = server.accept()
line = client.readLine()
client.writeLine( "echo: " & line )
client.close()
server.close()
```

### A TCP client

```js
client = socketNew( "tcp" ).connect( "127.0.0.1", 8080 )
println( client.writeLine( "ping" ).readLine() )
client.close()
```

Setup methods and writes **return the socket**, so calls chain.

## 🧩 Creating a Socket

```js
socketNew( type, [options] )
socketNew( { type: ..., ...options } )
```

The first argument is the type, or a struct that holds the type and the options together. Both of these create the same socket:

```js
socketNew( "tcp", { tls: true, timeout: 5000 } )
socketNew( { type: "tcp", tls: true, timeout: 5000 } )
```

| Type | For |
| :--- | :--- |
| `tcp` | Network streams. Supports [TLS](tls.md). |
| `unix` | Streams between processes on one machine, through a socket file. |
| `udp` | Datagrams. |

| Option | Default | Meaning |
| :--- | :--- | :--- |
| `tls` | none | `tcp` only. `true`, or a struct. See [TLS](tls.md). |
| `charset` | `UTF-8` | The charset of text reads and writes. |
| `timeout` | `0` | The default wait of a blocking call in milliseconds. `0` waits for ever. |

An unknown option, a struct together with an options argument, or a `tls` option on a `udp` or `unix` socket throws a `BoxSocketException`.

## 🔄 The Life of a Socket

A socket moves through a few states, and a call in the wrong state throws a [`BoxSocketException`](errors.md).

| State | How you get there | What you can call |
| :--- | :--- | :--- |
| new | `socketNew()` | `bind()`, `connect()`, `timeout()`, `mode()` |
| bound | `bind()` | `listen()` |
| listening | `listen()` | `accept()`, `address()` |
| connected | `connect()`, or the result of `accept()` | `readLine()`, `read()`, `write()`, `writeLine()`, `startTls()` |
| closed | `close()` | `isOpen()` |

A bound `udp` socket and a `udp` socket that has sent a datagram are connected, and use `send()` and `receive()`.

## 🖥️ Servers

### One thread per client

`accept()` returns a new connected socket for each client, so a thread (or a future) per client is natural:

```js
server = socketNew( "tcp" ).bind( "127.0.0.1", 8080 ).listen()

function serve( client ) {
    return asyncRun( () => {
        var line = client.readLine()
        while ( !isNull( line ) ) {
            client.writeLine( "echo: " & line )
            line = client.readLine()
        }
        client.close()
    } )
}

while ( server.isOpen() ) {
    try {
        serve( server.accept() )
    } catch ( BoxSocketException e ) {
        break
    }
}
```

`readLine()` returns `null` at the end of the stream, which is how the loop learns the client hung up. Calling `server.close()` from another thread ends the blocked `accept()` with a `BoxSocketException`.

### Unix sockets

```js
server = socketNew( "unix" )
    .bind( "/run/user/1000/app/events.sock" )
    .mode( "0600" )
    .listen()

client = server.accept()
client.writeLine( "hello " & client.readLine() )
```

```js
reply = socketNew( "unix" )
    .connect( "/run/user/1000/app/events.sock" )
    .writeLine( "status" )
    .readLine()
```

- `mode()` sets the permissions of the socket file when `listen()` creates it.
- The socket file must not exist when you bind. Closing the listening socket removes it.
- `address()` of a unix socket is `{ path }`.

{% hint style="warning" %}
`mode()` needs POSIX file permissions. On Windows it throws a `BoxSocketException`.
{% endhint %}

## 📨 UDP

```js
receiver = socketNew( "udp" ).bind( "127.0.0.1", 9000 )
socketNew( "udp" ).send( "ping", "127.0.0.1", 9000 )

message = receiver.receive( 1024, 2000 )
println( toString( message.data ) )
receiver.send( "pong", message.address.host, message.address.port )
```

- `receive( [maxBytes], [timeoutMs] )` returns `{ data, address: { host, port } }`. `data` is binary.
- A datagram longer than `maxBytes` is cut. The default is `65507`, the largest UDP payload.
- A socket that was never bound sends from a free port.

## ⏱️ Timeouts

Every call that waits takes an optional timeout in milliseconds as its last argument, and the socket has a default.

```js
try {
    line = client.readLine( 2000 )
} catch ( BoxSocketTimeoutException e ) {
    println( "nothing arrived" )
}
```

| Where | Meaning |
| :--- | :--- |
| `readLine( 2000 )` | This call only. |
| `socketNew( "tcp", { timeout: 5000 } )` | The default of this socket. |
| `socket.timeout( 5000 )` | Changes the default. |
| `0` | No limit. |

A timeout does **not** close the socket: the connection stays usable.

## 🔡 Text and Binary

- `write( data )` and `writeLine( text )` send a string in the socket charset, or binary data as it is.
- `readLine()` returns a string. It drops the line feed and a carriage return before it, and returns a partial last line.
- `read( maxBytes, [timeoutMs] )` returns up to `maxBytes` of binary data that has arrived, and `null` at the end of the stream.

```js
socket = socketNew( { type: "tcp", charset: "ISO-8859-1" } ).connect( "127.0.0.1", 8080 )
socket.write( "é" )
socket.write( binaryDecode( "00ff7f80", "hex" ) )
```

## 🎛️ Handlers

A socket can call functions instead of making you wait. Handlers run on a thread of their own for each socket, one call at a time and in order, so a slow handler only slows its own socket.

```js
// a server: the function runs once for each client
listener = socketNew( "tcp" ).bind( "127.0.0.1", 8080 ).listen( ( client ) => {
    client.onLine( ( line, socket ) => socket.writeLine( "echo: " & line ) )
} )

// a device that sends lines on its own
device = socketNew( "tcp" ).connect( "10.0.0.7", 9100 )
device.onError( ( error, socket ) => println( error.message ) )
    .onClose( ( socket ) => println( "device closed" ) )
    .onLine( ( line, socket ) => handle( line ) )
```

| Method | Runs |
| :--- | :--- |
| `listen( fn )`, `onAccept( fn )` | For each client of a listening socket, with the client. |
| `onOpen( fn )` | Once, when the loop starts, with the socket. |
| `onLine( fn )`, `onData( fn )`, `onDatagram( fn )` | For each line (string), chunk (binary) or datagram (`{ data, address }`), with the socket as the second argument. |
| `onError( fn )` | For an error in a handler or in the socket, with the error and the socket. |
| `onClose( fn )` | Once, when the socket closes, however it ends. |

- Attaching `onLine`, `onData` or `onDatagram` to a connected socket starts the loop, so attach `onOpen`, `onError` and `onClose` first.
- A socket delivers lines, bytes or datagrams, not two of them.
- A socket with handlers does not allow `readLine()`, `read()`, `receive()` or `accept()`, because the handlers read it. `write()` and `send()` still work, also from inside a handler.
- A handler has no caller, so its return value is ignored. To answer, call `write()` or `send()`.
- An error in a handler goes to `onError`, and reading goes on. Without `onError` the error is logged and the socket is closed. A failed read ends the loop.
- Handlers of different sockets run at the same time. Lock shared variables with `bx:lock`.

{% hint style="info" %}
Everything the handlers do is written to the `socket` logger, `socket.log`, with the other runtime logs. Raise or lower its level in the `logging.loggers` section of `boxlang.json`.
{% endhint %}

## 🔒 Closing

- `close()` closes the socket and is safe to call twice.
- `close()` from another thread ends a call that is waiting on the socket. That call throws a `BoxSocketException`.
- Closing a TLS socket sends the TLS close notice first.

## 🌐 MatchBox

The same API and the same behavior run on [MatchBox](../matchbox/README.md): a waiting call lets the other fibers run, so only the calling fiber waits. Unix sockets work on Linux and macOS, and sockets are not available in WebAssembly and ESP32 builds.

## 📚 Learn More

{% content-ref url="tls.md" %}
[tls.md](tls.md)
{% endcontent-ref %}

{% content-ref url="socket-object.md" %}
[socket-object.md](socket-object.md)
{% endcontent-ref %}

{% content-ref url="errors.md" %}
[errors.md](errors.md)
{% endcontent-ref %}

{% content-ref url="cookbook.md" %}
[cookbook.md](cookbook.md)
{% endcontent-ref %}
