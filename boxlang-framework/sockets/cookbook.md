---
description: Complete socket examples, from a line server to a TLS client and a UDP responder
icon: book-open
---

# 🍳 Socket Cookbook

{% hint style="info" %}
Sockets were added in **BoxLang 1.21.0**. Earlier versions do not have `socketNew()`.
{% endhint %}

## A line protocol server with a future per client

```js
server = socketNew( "tcp" ).bind( "127.0.0.1", 8080 ).listen()

function serve( client ) {
    return asyncRun( () => {
        var line = client.readLine()
        while ( !isNull( line ) ) {
            client.writeLine( line == "time" ? now() : "unknown: " & line )
            line = client.readLine()
        }
        client.close()
    } )
}

clients = []
for ( i = 1; i <= 3; i++ ) {
    clients.append( serve( server.accept( 10000 ) ) )
}
clients.each( ( f ) => f.get( 10000 ) )
server.close()
```

## A client that asks one question

```js
function ask( host, port, question ) {
    var socket = socketNew( "tcp", { timeout: 5000 } ).connect( host, port )
    try {
        return socket.writeLine( question ).readLine()
    } finally {
        socket.close()
    }
}

println( ask( "127.0.0.1", 8080, "time" ) )
```

## A Unix socket event bus

```js
path = getTempDirectory() & "/events.sock"
bus = socketNew( "unix" ).bind( path ).mode( "0600" ).listen()

publisher = asyncRun( () => {
    var peer = bus.accept( 5000 )
    peer.writeLine( "started" )
    peer.writeLine( "stopped" )
    peer.close()
} )

subscriber = socketNew( "unix" ).connect( path )
line = subscriber.readLine( 5000 )
while ( !isNull( line ) ) {
    println( "event: " & line )
    line = subscriber.readLine( 5000 )
}
subscriber.close()
publisher.get( 5000 )
bus.close()
```

## A UDP responder

```js
responder = socketNew( "udp" ).bind( "127.0.0.1", 9000 )

asyncRun( () => {
    var message = responder.receive( 1024, 5000 )
    responder.send( ucase( toString( message.data ) ), message.address.host, message.address.port )
} )

client = socketNew( "udp" )
client.send( "hello", "127.0.0.1", 9000 )
println( toString( client.receive( 1024, 5000 ).data ) )
```

## A TLS client with a private CA

```js
client = socketNew( "tcp", {
    tls: { trust: "/certs/ca.pem" },
    timeout: 5000
} ).connect( "api.internal", 8443 )

client.writeLine( "status" )
println( client.readLine() )
client.close()
```

## Reading binary

```js
socket = socketNew( "tcp" ).connect( "127.0.0.1", 8080 )
socket.write( binaryDecode( "01020304", "hex" ) )
bytes = socket.read( 1024, 2000 )
println( binaryEncode( bytes, "hex" ) )
socket.close()
```

## Cancel a blocked read from another thread

```js
reader = asyncRun( () => {
    try {
        return socket.readLine( 0 )
    } catch ( BoxSocketException e ) {
        return "closed"
    }
} )

sleep( 100 )
socket.close()
println( reader.get( 2000 ) )
```

## A lab analyzer with acknowledgements

A line protocol where each record is answered with `ACK` or `NAK`, and the device reports on its own at the end:

```js
inbox = { lines: [] }
alarm = futureNew()

device = socketNew( "tcp" ).connect( "10.0.0.7", 9100 )
device.onLine( ( line ) => {
    inbox.lines.append( line )
    if ( line.startsWith( "ALARM" ) ) {
        alarm.complete( line )
    }
} )

device.writeLine( "ENQ" )
device.writeLine( "R|glucose|5.4|9" )
device.writeLine( "L" )
println( alarm.get( 10000 ) )
```

## A framed binary instrument

Frames of STX, length, payload, ETX and a checksum can arrive in pieces or several at once, so keep a buffer and take frames from it:

```js
instrument = socketNew( "tcp" ).bind( "0.0.0.0", 9200 ).listen( ( host ) => {
    var buffer = { hex: "" }
    host.onData( ( bytes, socket ) => {
        buffer.hex &= binaryEncode( bytes, "hex" )
        while ( len( buffer.hex ) >= 4 ) {
            var size = inputBaseN( mid( buffer.hex, 3, 2 ), 16 )
            var total = 8 + size * 2
            if ( len( buffer.hex ) < total ) {
                break
            }
            // check the frame here, then answer with ACK (06) or NAK (15)
            socket.write( binaryDecode( "06", "hex" ) )
            buffer.hex = mid( buffer.hex, total + 1, len( buffer.hex ) )
        }
    } )
} )
```
