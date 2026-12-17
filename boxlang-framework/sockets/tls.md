---
description: TLS for TCP sockets, with certificate and host name checks, private CAs, client certificates, mutual TLS and STARTTLS
icon: lock
---

# 🔒 TLS

{% hint style="info" %}
Sockets were added in **BoxLang 1.21.0**. Earlier versions do not have `socketNew()`.
{% endhint %}

A `tcp` socket speaks TLS when you give it the `tls` option. A TLS client **verifies the certificate chain and the host name** by default, so a connection to the wrong server fails instead of leaking data.

```js
client = socketNew( "tcp", { tls: true } ).connect( "mail.example.com", 993 )
println( client.readLine() )
client.close()
```

{% hint style="info" %}
`tls` is for `tcp` sockets only. A `udp` or `unix` socket with `tls` throws a `BoxSocketException`. TLS 1.2 and 1.3 are used.
{% endhint %}

## ⚙️ The `tls` Option

`tls` is `true`, `false`, or a struct. An unknown key throws a `BoxSocketException`, so a typo does not silently turn verification off.

| Key | Default | Meaning |
| :--- | :--- | :--- |
| `verify` | `true` | `false` accepts any certificate. Use it only for tests. |
| `trust` | none | A PEM file with extra certificate authorities. On a server with `clientAuth`, the only authorities trusted for clients. |
| `clientCert` | none | A PKCS12 file with a certificate and private key. A client sends it, a server presents it. |
| `clientCertPassword` | empty | The password of the PKCS12 file. |
| `serverName` | the host | The name the certificate is checked against, and the name sent as SNI. |
| `clientAuth` | `false` | `"required"` on a server asks every client for a certificate. |

`clientCert` and `clientCertPassword` are the same names as in [`http()`](../http-calls.md).

## ✅ What a Client Checks

1. The certificate chain ends in a trusted authority: the default trust store, plus the `trust` file.
2. The certificate is valid for the host you connected to: a DNS name, or an IP address in the certificate for an IP host.

### A private certificate authority

```js
client = socketNew( "tcp", { tls: { trust: "/certs/ca.pem" } } ).connect( "db.internal", 5433 )
```

### Connecting by IP address

The certificate needs an IP entry for the address. If it only has a name, set `serverName`:

```js
client = socketNew( "tcp", { tls: { trust: "/certs/ca.pem", serverName: "db.internal" } } ).connect( "10.0.0.7", 5433 )
```

### Skipping verification

```js
client = socketNew( "tcp", { tls: { verify: false } } ).connect( "localhost", 8443 )
```

{% hint style="danger" %}
`verify: false` removes the protection TLS gives against someone in the middle. Do not use it outside tests.
{% endhint %}

## 🖥️ A TLS Server

A server needs an identity: a PKCS12 file with its certificate and private key.

```js
server = socketNew( {
    type: "tcp",
    tls: { clientCert: "/certs/server.p12", clientCertPassword: "secret" }
} ).bind( "0.0.0.0", 8443 ).listen()

client = server.accept()
client.writeLine( "echo: " & client.readLine() )
client.close()
```

Without `clientCert`, `listen()` throws a `BoxSocketException`. The handshake runs when the accepted socket first reads or writes. If it fails, that call throws, and the server keeps accepting.

### Creating a test identity

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" -keyout key.pem -out cert.pem
openssl pkcs12 -export -inkey key.pem -in cert.pem -out server.p12 -passout pass:secret
```

## 🤝 Mutual TLS

The server asks for a client certificate and trusts only the authorities in `trust`:

```js
server = socketNew( { type: "tcp", tls: {
    clientCert: "/certs/server.p12",
    clientCertPassword: "secret",
    trust: "/certs/clients-ca.pem",
    clientAuth: "required"
} } ).bind( "0.0.0.0", 8443 ).listen()
```

The client sends its certificate:

```js
client = socketNew( "tcp", { tls: {
    trust: "/certs/server-ca.pem",
    clientCert: "/certs/client.p12",
    clientCertPassword: "secret"
} } ).connect( "api.internal", 8443 )
```

`clientAuth: "required"` without `trust` throws a `BoxSocketException`. A client without a certificate fails. With TLS 1.3 the failure can show up on the first read instead of on `connect()`, so catch around the whole exchange.

## ⬆️ STARTTLS

Some protocols (SMTP, IMAP, PostgreSQL) start in plain text and upgrade the same connection. `startTls()` does that:

```js
mail = socketNew( "tcp" ).connect( "smtp.example.com", 587 )
mail.readLine()
mail.writeLine( "EHLO client.example.com" )
mail.writeLine( "STARTTLS" )
mail.readLine()

mail.startTls( { trust: "/certs/ca.pem" } )
println( mail.isEncrypted() )
```

- `startTls()` with no argument uses the socket's `tls` option, or `true`.
- A socket you got from `accept()` upgrades as the **server**, so pass `clientCert`.
- It throws a `BoxSocketException` when received bytes are still unread, because they were not encrypted. Read everything the peer sent before the upgrade, then upgrade.
- If the handshake fails, the socket is closed.

`isEncrypted()` tells you whether the connection uses TLS now.

## 🛠️ Troubleshooting

| Symptom | Cause |
| :--- | :--- |
| `The TLS handshake failed` with an unknown certificate authority | The server's CA is not trusted. Add it as `trust`. |
| The handshake fails on a host name | The certificate is not valid for the name or IP you used. Fix the certificate, or set `serverName`. |
| `A TLS server needs the tls option clientCert` | `listen()` on a TLS socket without an identity. |
| `Could not read the tls clientCert file` | A wrong path, a wrong password or a file that is not PKCS12. |
