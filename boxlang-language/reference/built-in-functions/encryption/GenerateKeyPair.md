[comment]: # (Note: This documentation is generated dynamically in the build process.  To modify the contents, change the javadoc on the _invoke method of the BIF class)

# Function: `GenerateKeyPair`

Generates an asymmetric key pair and returns it as a struct with the keys `algorithm`, `privateKey` (Base64 PKCS8 DER), `publicKey` (Base64 X.509 SPKI DER), `privatePem` and `publicPem`. An unsupported algorithm, or a `keySize`/`curve` which does not apply to the algorithm, throws an exception.

## Method Signature

```
GenerateKeyPair(algorithm=[string], keySize=[numeric], curve=[string])
```

### Arguments

| Argument | Type | Required | Description | Default |
|----------|------|----------|-------------|---------|
| `algorithm` | `string` | `true` | The algorithm: Ed25519, Ed448, X25519, X448, RSA or EC (case-insensitive). |  |
| `keySize` | `numeric` | `false` | RSA only: 2048 (default), 3072 or 4096. |  |
| `curve` | `string` | `false` | EC only: secp256r1 (default), secp384r1 or secp521r1. |  |

## Examples

### Ed25519 keys for signing

```java
keys = generateKeyPair( "Ed25519" )
fileWrite( "release.key", keys.privatePem )
fileWrite( "release.pub", keys.publicPem )
```

The PEM files are the same format as `openssl genpkey -algorithm ed25519`, so OpenSSL reads them and `signatureCreate()` and `signatureVerify()` read OpenSSL's.

### RSA and EC options

```java
rsa = generateKeyPair( "RSA", 4096 )
ec  = generateKeyPair( algorithm = "EC", curve = "secp384r1" )
```

{% hint style="warning" %}
Keep `privateKey` and `privatePem` secret. Store them in a secret manager or an environment variable, not in source control.
{% endhint %}

## Related

  * [GenerateKeyPair](./GenerateKeyPair.md)
  * [SignatureCreate](./SignatureCreate.md)
  * [SignatureVerify](./SignatureVerify.md)
  * [Hash](./Hash.md)
  * [Hmac](./Hmac.md)
