---
description: Trust internal hosts and private certificate authorities with BoxLang's managed trust store, a store you supply, or the operating system trust store
icon: shield-check
---

# 🔐 Trust Store Management

{% hint style="info" %}
Trust store management was added in **BoxLang 1.21.0**.
{% endhint %}

Java's default trust store only holds public certificate authorities and is part of the JRE, so it knows nothing about your company's private CA or an internal host's self-signed certificate. BoxLang keeps a trust store of its own so an application can trust those certificates without editing the JRE:

```boxlang
sslCertificateInstall( "myintranetsite.com" )
```

That host is now trusted for every HTTP/S call BoxLang makes. No JVM restart is needed: the change takes effect immediately, and the very next HTTP call uses the new trust. The trust also survives a JRE upgrade.

## 🎯 How Trust Is Decided

A certificate is trusted if **any** of these sources trusts it:

| Source | Where it lives |
| :--- | :--- |
| Store you supply (`externalStore`) | A keystore (`.p12`, `.jks`) or a single certificate (`.cer`, `.crt`, `.pem`) you already have |
| BoxLang's managed store | `<boxlang-home>/security/boxlang-truststore.p12`, created by the first install or import |
| Java's default trust store | `cacerts`, or `javax.net.ssl.trustStore` when set |
| Operating system trust store | The Windows or macOS certificate store, or the Linux CA bundle |

This applies to every outbound call made through BoxLang's HTTP stack: `http()`, `bx:http`, `soap()`, web services (`createObject( "webservice" )`, `bx:invoke` and WSDL fetching), `bx:schedule` task URLs and remote file reads.

## 🧩 Common Use Cases

### A corporate trust store file

IT hands you `corp-ca.p12` (or a `.jks`) and you point BoxLang at it:

```json
"security": {
    "ssl": {
        "trust": {
            "externalStore": {
                "path": "/etc/boxlang/corp-ca.p12",
                "password": "changeit"
            }
        }
    }
}
```

BoxLang then trusts every certificate in that store.

A single certificate works the same way. Its `password` is not used:

```json
"security": {
    "ssl": {
        "trust": {
            "externalStore": {
                "path": "/etc/boxlang/corp-ca.cer"
            }
        }
    }
}
```

### An internal host with no certificate file

A request to `myintranetsite.com` fails on a certificate error and there is no certificate file to be had. Either install it on demand:

```boxlang
sslCertificateInstall( "myintranetsite.com" )
```

Or declare the host so it is imported automatically the first time the runtime starts:

```json
"security": {
    "ssl": {
        "trust": {
            "importCertsFromHosts": [
                "myintranetsite.com",
                "dev.internal:8443"
            ]
        }
    }
}
```

A service on a custom port works the same way:

```boxlang
sslCertificateInstall( "dev.internal", 8443 )
sslCertificateInstall( "https://dev.internal:8443/" )
```

### A corporate proxy or security appliance

An appliance that inspects HTTPS traffic re-signs it with its own CA. That CA is in your OS trust store, but Java does not read the OS trust store, so every external call fails. BoxLang includes the OS trust store by default (`includeOSStore: true`), which covers it without any configuration. Set it to `false` to leave the OS store out.

## ⚙️ Configuration

All trust settings live under `security.ssl` in `boxlang.json`:

| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `security.ssl.trust.externalStore.path` | path | none | A trust store you supply: a keystore (`.p12`, `.jks`) or a single certificate (`.cer`, `.crt`, `.pem`). When unset, this source contributes nothing. |
| `security.ssl.trust.externalStore.password` | string | `changeit` | Password for the store you supply. Unused when it holds a plain certificate. |
| `security.ssl.trust.storePassword` | string | `changeit` | Password of the store BoxLang manages. |
| `security.ssl.trust.includeOSStore` | boolean | `true` | Also trust the operating system's certificate store. |
| `security.ssl.trust.importCertsFromHosts` | array of strings | `[]` | Hosts whose certificate chains are imported into the managed store on first use. Accepts a host, `host:port` or a URL. |
| `security.ssl.setJVMDefaultSSLContext` | boolean | `true` | Also install BoxLang's SSL context as the JVM-wide default. Set to `false` in embedded setups. |

```json
"security": {
    "ssl": {
        "trust": {
            "externalStore": {
                "path": "${boxlang-home}/config/corp-ca.p12",
                "password": "changeit"
            },
            "storePassword": "changeit",
            "includeOSStore": true,
            "importCertsFromHosts": [
                "myintranetsite.com",
                "dev.internal:8443"
            ]
        },
        "setJVMDefaultSSLContext": true
    }
}
```

`externalStore` is omitted by default, so you only add it when you have a store to use.

### The Store BoxLang Manages

| Concern | Value |
| :--- | :--- |
| Location | `<boxlang-home>/security/boxlang-truststore.p12` |
| Format | PKCS#12 |
| When it exists | After the first `sslCertificateInstall` or automatic import |
| Password | `security.ssl.trust.storePassword` |

The location is not configurable: it is one store per runtime home. Use `externalStore` to trust a file that lives elsewhere, or the `path` argument of the BIFs.

Installing into or removing from the managed store takes effect immediately, with no JVM restart. Cached HTTP clients are cleared, so the next request builds a fresh client with the new trust.

### Importing Hosts on First Use

`importCertsFromHosts` is the declarative form of `sslCertificateInstall`. Each entry is reduced to a host and optional port: `https://internal.corp/some/path` imports from `internal.corp` on port 443, and `dev.internal:8443` imports from `dev.internal` on port 8443.

* Each configured host is imported **once**. Completed imports are recorded in `<boxlang-home>/security/imported-hosts.txt`, one host per line. Remove a line, or delete the file, to have that host imported again.
* A host is recorded only after its import succeeds, so an unreachable host is retried on the next start.
* Hosts are fetched in parallel with a 2-second deadline each, covering name lookup, connection, handshake and reading the chain. A host that fails is logged and skipped; it never stops startup or the other hosts.
* Trust is granted to the certificate, not the host or port. Once imported, that certificate is trusted for every host and port that presents it. Remove it to revoke trust.

{% hint style="warning" %}
**Trust on first use:** an import trusts whatever certificate the host presents at that moment. On an untrusted network, a man-in-the-middle attack can substitute a different certificate, which then stays trusted. Make sure you are on a network you trust when importing certificates from a host. The safest method is to obtain the certificates directly and provide them explicitly in an `externalStore` instead. You can also compare the SHA-256 fingerprint `sslCertificateList` returns with the value your CA publishes.
{% endhint %}

### JVM-Wide Default SSL Context

By default (`setJVMDefaultSSLContext: true`), BoxLang also installs its SSL context as the JVM-wide default. A third-party library that builds its own HTTPS connection and asks the JVM for the default SSL context then sees the same trust, including certificates you installed. BoxLang's own HTTP stack uses the trust stores whether this is on or off.

When BoxLang is embedded in a shared JVM (Spring Boot, JSR-223), if you don't want the host app to use BoxLang's managed trust stores, set it to `false` instead, so only BoxLang's own HTTP calls use its trust stores and the host application's default SSL settings are left alone:

```json
"security": {
    "ssl": {
        "setJVMDefaultSSLContext": false
    }
}
```

## 🧰 Certificate BIFs

* `sslCertificateInstall( host, port=443, [path], [password] )` — connects to a host, reads the certificate chain it presents, and stores the whole chain. By default it goes into BoxLang's managed trust store and is trusted immediately, with no JVM restart. Returns a query of the stored certificates.
* `sslCertificateList( [host], [port=443] )` — with a host, returns the certificate chain that host presents. Without one, lists every certificate in the trust stores: the supplied store, the managed store, the Java default store and the OS store. The `type` and `path` columns say which store each row came from.
* `sslCertificateRemove( alias, [path], [password] )` — removes one certificate by its alias or any of its SHA-256 or SHA-1 fingerprints. Returns `true` when removed and `false` when nothing matched. Removing from the managed store withdraws trust immediately, with no JVM restart.

See the function reference pages for arguments, result columns and examples.

## 🔄 Picking Up Changes

Installs, imports and removals take effect immediately. When a store file is changed outside the running application, for example a certificate rotated on a host or a replaced `externalStore` file, clear the trust store cache to re-read the stores:

```boxlang
systemCacheClear( "ssltruststore" )
```

That re-reads every store and forgets the record of imported hosts, so every host in `importCertsFromHosts` is fetched again there and then. Hosts are fetched in parallel, so a host that is down can hold the call up to the 2-second import deadline.

`systemCacheClear( "httpclients" )` clears only the cached HTTP clients and touches no trust state. `systemCacheClear( "http" )` does both. Installing or removing a certificate in the managed store clears the cached HTTP clients automatically.

## 🛠️ Troubleshooting

### Logging trust decisions

At `DEBUG`, the `http` logger in `logs/http.log` already records each outgoing request and its outcome, including the URL. For a certificate error, raise that logger to `TRACE` in `boxlang.json`:

```json
"logging": {
    "loggers": {
        "http": {
            "level": "TRACE"
        }
    }
}
```

Each TLS handshake then writes one plain-language report: the certificates the other side presented, their expiry dates and SHA-256 fingerprints, which stores trusted or did not trust them, the result, and on failure the reason plus the original Java message last.

```
SSL: checking the certificate the server presented
  Server's own certificate
    Valid for      : internal.corp, *.internal.corp, 10.0.0.5
    Expiry         : 11/05/2026 to 02/03/2027 - valid (expires in 17 days)
    Fingerprint    : 4eb2ea5c51456c1a45f28d17e06f61ae9575e3531077ffdcff7df8c2e50fa922
  Intermediate Cert
    Issued to      : CN=Acme Issuing CA, O=Acme Corp
    Expiry         : 01/01/2024 to 01/01/2034 - valid (expires in 3017 days)
    Fingerprint    : e6fe22bf45e4f0d3b85c59e02c0f495418e1eb8d3210f788d48cd5e1cb547cd4
  Root Certificate
    Issued to      : CN=Acme Root CA, O=Acme Corp
    Expiry         : 01/01/2020 to 06/01/2025 - EXPIRED on 06/01/2025 (198 days ago)
    Fingerprint    : 3ee0278df71fa3c125c4cd487f01d774694e6fc57e0cd94c24efd769133918e5
  Not trusted by Your external store [/etc/boxlang/corp-ca.p12]
  Not trusted by BoxLang's managed store [C:\Users\me\.boxlang\security\boxlang-truststore.p12]
  Not trusted by Java's own trust store [C:\...\lib\security\cacerts]
  Not trusted by The OS trust store
  Result: NOT TRUSTED
  Why: another certificate that came with it has EXPIRED
  Java's message: PKIX path building failed: ...
```

On success the report ends with `Result: TRUSTED by <store>`. A store that is not configured, not enabled, or has no file yet has no line. The certificates are named by role: the other side's own certificate first, then `Intermediate Cert`, `Intermediate Cert 2`, and so on, and `Root Certificate` for the root. The `Fingerprint` is the SHA-256 fingerprint of the whole certificate, the same value as the `alias` in `sslCertificateList` and the fingerprint a browser shows (the "Thumbprint" in Windows' certificate viewer is SHA-1, so it differs).

Set the logger back to `INFO` when done: TRACE writes a report for every handshake.

{% hint style="info" %}
The report covers the trust decision only. The hostname check runs after it: compare the host you called against the `Valid for` names. Also, a resumed TLS session sends no certificate, so nothing is reported for it.
{% endhint %}

### A store cannot be read

A store with a wrong password or a corrupt file does not stop anything. The problem is logged once at error level and that store is skipped, so the other stores still apply. `systemCacheClear( "ssltruststore" )` re-reads it and reports the problem again if it persists.

`sslCertificateList()` and `sslCertificateInstall()` are explicit calls: they fail with an error if a store cannot be opened, rather than returning an empty result.
