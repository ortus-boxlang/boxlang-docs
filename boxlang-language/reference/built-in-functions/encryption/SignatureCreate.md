[comment]: # (Note: This documentation is generated dynamically in the build process.  To modify the contents, change the javadoc on the _invoke method of the BIF class)

# Function: `SignatureCreate`

Signs data with a private key and returns the signature. Ed25519 and Ed448 signatures are deterministic, so the same data and key always give the same signature, and they match what OpenSSL's `pkeyutl -sign -rawin` produces. Check a signature with `signatureVerify()`.

## Method Signature

```
SignatureCreate(data=[any], privateKey=[string], algorithm=[string], encoding=[string])
```

### Arguments

| Argument | Type | Required | Description | Default |
|----------|------|----------|-------------|---------|
| `data` | `any` | `true` | The data to sign: a string, signed as its UTF-8 bytes, or a binary value. |  |
| `privateKey` | `string` | `true` | The private key as PEM or Base64 PKCS8 DER: the `privatePem` or `privateKey` value from `generateKeyPair()`, or an OpenSSL private key file. |  |
| `algorithm` | `string` | `false` | The signature algorithm: Ed25519 or Ed448, case insensitive. | `Ed25519` |
| `encoding` | `string` | `false` | How the signature is returned: `binary`, `base64` or `hex`. | `binary` |

### Returns

The signature: 64 bytes for Ed25519 or 114 for Ed448 when `binary`, otherwise a Base64 or lowercase hex string.

### Errors

| Type | When |
|------|------|
| `InvalidKey` | The key cannot be read, is a public key, or does not fit the algorithm. |
| `UnsupportedAlgorithm` | The algorithm is not Ed25519 or Ed448. |
| `InvalidArgument` | The encoding is not `binary`, `base64` or `hex`. |

## Examples

### Sign and check a message

```java
keys = generateKeyPair( "Ed25519" )
sig  = signatureCreate( "hello", keys.privatePem )
signatureVerify( "hello", sig, keys.publicPem ) // true
```

### Sign a release file

```java
signature = signatureCreate( fileReadBinary( "catalog.json" ), getSystemSetting( "RELEASE_SIGNING_KEY" ) )
fileWrite( "catalog.json.sig", signature )
```

### Text signatures

```java
sigHex    = signatureCreate( "hello", keys.privatePem, "Ed25519", "hex" )
sigBase64 = signatureCreate( "hello", keys.privatePem, "Ed25519", "base64" )
```

## Related

  * [GenerateKeyPair](./GenerateKeyPair.md)
  * [SignatureCreate](./SignatureCreate.md)
  * [SignatureVerify](./SignatureVerify.md)
  * [Hash](./Hash.md)
  * [Hmac](./Hmac.md)
