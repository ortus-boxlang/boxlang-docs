---
description: Every method of the socket object that socketNew() returns
icon: list
---

# 📖 Socket Object Reference

{% hint style="info" %}
Sockets were added in **BoxLang 1.21.0**. Earlier versions do not have `socketNew()`.
{% endhint %}

`socketNew()` returns a socket object. Method names are not case sensitive. See [Sockets](README.md) for how they fit together.

## 🛠️ Setup

These return the socket, so calls chain.

| Method | Types | Purpose |
| :--- | :--- | :--- |
| `bind( path )` | `unix` | Sets the socket file path. |
| `bind( host, port )` | `tcp`, `udp` | Binds to an address. Port `0` picks a free port. A `udp` socket is ready to receive after this. |
| `bind( port )` | `tcp`, `udp` | Binds to all addresses (`0.0.0.0`). |
| `listen( [backlog] )` | `tcp`, `unix` | Starts a server. The default backlog is `50`. A bound socket only. |
| `connect( path )` | `unix` | Connects a client. |
| `connect( host, port )` | `tcp` | Connects a client. Tries every address the host resolves to. |
| `timeout( ms )` | all | Sets the default wait of a blocking call. `0` waits for ever. |
| `mode( permissions )` | `unix` | The permissions of the socket file, such as `"0600"`. Before `listen()`. |
| `startTls( [options] )` | `tcp` | Upgrades a connected socket to TLS. See [TLS](tls.md). |

## 📡 Server

| Method | Returns | Purpose |
| :--- | :--- | :--- |
| `accept( [timeoutMs] )` | socket | Waits for a client and returns its connected socket. The new socket has the charset, timeout and TLS settings of the server. |

## 🔁 Stream I/O

| Method | Returns | Purpose |
| :--- | :--- | :--- |
| `readLine( [timeoutMs] )` | string or `null` | The next line without its line ending. `null` at the end of the stream. A partial last line is returned. |
| `read( maxBytes, [timeoutMs] )` | binary or `null` | Up to `maxBytes` bytes that have arrived. `null` at the end of the stream. |
| `write( data )` | the socket | Sends a string (in the socket charset) or binary data. |
| `writeLine( text )` | the socket | Sends `text` and a line feed. |
| `flush()` | the socket | Checks the socket is connected. Writes go out at once. |

A line longer than 16 MB throws a `BoxSocketException`.

## 📨 UDP

| Method | Returns | Purpose |
| :--- | :--- | :--- |
| `send( data, host, port )` | the socket | Sends one datagram. Binds a free port first when the socket was never bound. |
| `receive( [maxBytes], [timeoutMs] )` | struct | `{ data, address: { host, port } }`. `data` is binary. A longer datagram is cut to `maxBytes`. The default is `65507`. |

## ℹ️ State

| Method | Returns | Purpose |
| :--- | :--- | :--- |
| `isOpen()` | boolean | `false` after `close()`. |
| `isConnected()` | boolean | A connected stream socket, or a `udp` socket that is bound or has sent. |
| `isListening()` | boolean | A server that accepts connections. |
| `isEncrypted()` | boolean | The connection uses TLS. |
| `type()` | string | `unix`, `tcp` or `udp`. |
| `address()` | struct | The local address: `{ host, port }`, or `{ path }` for `unix`. An empty struct when there is none yet. |
| `remoteAddress()` | struct | The other end of a connection, in the same form. |

## 🎛️ Handlers

These take a function and return the socket, so calls chain. See [Handlers](README.md#handlers).

| Method | The function is called with |
| :--- | :--- |
| `listen( fn )`, `onAccept( fn )` | The client socket, for each client. |
| `onOpen( fn )` | The socket, once when the loop starts. |
| `onLine( fn )` | The line and the socket, for each line. |
| `onData( fn )` | The bytes and the socket, for each chunk. |
| `onDatagram( fn )` | The datagram struct and the socket, for each datagram. |
| `onError( fn )` | The error and the socket. |
| `onClose( fn )` | The socket, once when it closes. |

## 🔚 Closing

| Method | Purpose |
| :--- | :--- |
| `close()` | Closes the socket. Safe to call twice. Ends a call blocked on this socket in another thread. A listening `unix` socket removes its file. |

## ⏳ Timeout Rules

- A timeout argument beats the socket default.
- `0` means no limit.
- A negative timeout throws a `BoxSocketException`.
- A timeout throws a [`BoxSocketTimeoutException`](errors.md) and leaves the socket usable.
