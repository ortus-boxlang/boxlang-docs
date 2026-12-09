# Function: `RedisClearByPrefix`

Clears the keys of a Redis cache that start with one or more literal prefixes, without pulling the keys into the application. Redis matches with `SCAN` and keys are removed with batched `UNLINK`. Works with the standalone, sentinel and cluster providers.

## Method Signature

```
RedisClearByPrefix( cacheName, prefix, maxKeys=0 )
```

### Arguments

| Argument | Type | Required | Description | Default |
|----------|------|----------|-------------|---------|
| `cacheName` | `string` | `true` | The name of the Redis cache. | |
| `prefix` | `any` | `true` | The literal start of the keys to clear, without the key prefix of the cache. A string or an array of strings. | |
| `maxKeys` | `numeric` | `false` | The most keys to remove. `0` for no limit. | `0` |

### Returns

A struct with `cacheName`, `prefixes`, `deleted`, `nodes`, `durationMs` and `truncated` (`true` when it stopped at `maxKeys` and more matching keys may remain).

### Throws

* `InvalidCacheType` if the cache is not a Redis cache.
* `BoxRuntimeException` if a prefix is not a string, `maxKeys` is negative, or Redis cannot be reached.

## Examples

```js
result = redisClearByPrefix( "myRedisCache", "user-sessions:" )

result = redisClearByPrefix(
    cacheName = "myRedisCache",
    prefix    = [ "feeds-", "index-" ],
    maxKeys   = 100000
)

if ( result.truncated ) {
    println( "More keys remain, run it again" )
}
```

## Notes

* Only keys of the given cache are touched. Prefixes are literal, so `* ? [ ] \` are not wildcards.
* An empty prefix removes every key of the cache. It is refused on a cache without a `keyprefix`.
* Each prefix is one pass over the Redis keyspace. Keep the list short.

See also: [Clearing by Key Prefix](../../code-usage.md#clearing-by-key-prefix)
