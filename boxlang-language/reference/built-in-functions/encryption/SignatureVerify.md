[comment]: # (Note: This documentation is generated dynamically in the build process.  To modify the contents, change the javadoc on the _invoke method of the BIF class)

# Function: `SignatureVerify`

Checks that a signature was made over the data by the private key that matches the public key. A wrong, changed or malformed signature returns false; only a key that cannot be read or an unsupported algorithm throws.

## Method Signature

```
SignatureVerify(data=[any], signature=[any], publicKey=[string], algorithm=[string])
```

### Arguments

| Argument | Type | Required | Description | Default |
|----------|------|----------|-------------|---------|
| `data` | `any` | `true` | The exact data that was signed: a string, read as its UTF-8 bytes, or a binary value. |  |
| `signature` | `any` | `true` | The signature: a binary value, or a hex or Base64 string. |  |
| `publicKey` | `string` | `true` | The public key as PEM or Base64 X.509 SPKI DER: the `publicPem` or `publicKey` value from `generateKeyPair()`, or an OpenSSL public key file. |  |
| `algorithm` | `string` | `false` | The signature algorithm: Ed25519 or Ed448, case insensitive. | `Ed25519` |

### Returns

`true` when the signature is valid, `false` otherwise.

### Errors

| Type | When |
|------|------|
| `InvalidKey` | The key cannot be read, is a private key, or does not fit the algorithm. |
| `UnsupportedAlgorithm` | The algorithm is not Ed25519 or Ed448. |

## Examples

### Check a downloaded file

```java
publicKey = fileRead( "release.pub" )
catalog   = fileReadBinary( "catalog.json" )
signature = fileReadBinary( "catalog.json.sig" )

if ( !signatureVerify( catalog, signature, publicKey ) ) {
	throw( type = "SignatureInvalid", message = "The catalog signature does not match the release key" )
}
```

### Signatures made by OpenSSL

```bash
openssl pkeyutl -sign -rawin -inkey release.key -in catalog.json -out catalog.json.sig
```

`signatureVerify()` checks that `.sig` file with the matching `release.pub` as it is.

{% hint style="info" %}
Check the signature before you parse or use the data. A `false` result means the data changed, the signature is for other data, or it was made with another key.
{% endhint %}

## Related

  * [GenerateKeyPair](./GenerateKeyPair.md)
  * [SignatureCreate](./SignatureCreate.md)
  * [SignatureVerify](./SignatureVerify.md)
  * [Hash](./Hash.md)
  * [Hmac](./Hmac.md)
