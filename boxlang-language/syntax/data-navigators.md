---
description: >-
  Data Navigators provide a fluent, safe way to navigate and extract data from
  complex data structures in BoxLang
icon: map
---

# Data Navigators

Data Navigators are a powerful BoxLang feature that provides a fluent, chainable interface for safely navigating and extracting data from complex data structures. Whether you're working with JSON files, API responses, configuration data, or nested structures, Data Navigators eliminate the need for verbose null checking and provide elegant error handling.

## 🎯 Why Use Data Navigators?

Data Navigators solve common problems when working with complex data:

✅ **Safe Navigation** - No more "key doesn't exist" errors when traversing nested structures

✅ **Fluent Interface** - Chainable methods that read like natural language

✅ **Dynamic Typing** - BoxLang automatically handles type conversions

✅ **Multiple Data Sources** - Works with JSON strings, files, structures, maps, and more

✅ **Flexible Extraction** - Get values with defaults, throw on missing data, or check existence

✅ **Conditional Processing** - Execute code only when values are present

✅ **Scoped Navigation** - Get a navigator for a nested section with `from()` and read keys relative to it

### Traditional vs Navigator Approach

```js
// ❌ Traditional: Verbose null checking
if ( structKeyExists( config, "database" ) ) {
    if ( structKeyExists( config.database, "connection" ) ) {
        if ( structKeyExists( config.database.connection, "pool" ) ) {
            maxSize = config.database.connection.pool.maxSize ?: 10;
        } else {
            maxSize = 10;
        }
    } else {
        maxSize = 10;
    }
} else {
    maxSize = 10;
}

// ✅ With Navigator: Clean and safe
maxSize = dataNavigate( config ).getOrDefault( "database.connection.pool.maxSize", 10 )
```

## 🚀 Getting Started

### Creating a Data Navigator

Use the `dataNavigate()` BIF to create a navigator from various data sources:

```mermaid
graph LR
    A[Data Sources] --> B[dataNavigate]
    B --> C[Navigator]

    D[Struct/Map] --> B
    E[JSON String] --> B
    F[JSON File Path] --> B
    G[Java Map] --> B

    style B fill:#e1f5ff
    style C fill:#e1ffe1
```

```js
// From a structure
config = {
    "app": {
        "name": "MyApp",
        "version": "1.0.0",
        "database": {
            "host": "localhost",
            "port": 5432,
            "ssl": true
        }
    }
};
nav = dataNavigate( config );

// From a JSON string
jsonData = '{"users": [{"name": "Alice", "age": 30}, {"name": "Bob", "age": 25}]}';
nav = dataNavigate( jsonData );

// From a JSON file
nav = dataNavigate( "/path/to/config.json" );

// From a Java Map
javaMap = createObject( "java", "java.util.HashMap" ).init();
javaMap.put( "key", "value" );
nav = dataNavigate( javaMap );
```

{% hint style="info" %}
**Auto-Detection**: The `dataNavigate()` BIF automatically detects the data source type. If a string is a valid file path, it loads the JSON file; any other string is parsed as JSON; a struct or Java `Map` is used as is. JSON input (string or file) must be a JSON object: a top-level JSON array in a string throws `The JSON data must be a Map...`, a JSON file whose top level is not an object throws `The JSON data in [path] must be a Map...`, and invalid JSON throws a parse error. Any other type (a number, a query, etc.) throws a `BoxRuntimeException`.
{% endhint %}

### Basic Navigation

Navigate through nested structures using the fluent interface:

```mermaid
graph TD
    A[Create Navigator] --> B[from: Navigate to Section]
    B --> C{Data Exists?}
    C -->|Yes| D[Get Values]
    C -->|No| E[Empty Navigator]
    D --> F[has: Check Keys]
    D --> G[getOrDefault: Retrieve with Default]
    E --> G
    G --> H[Continue Chain]

    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#ffe1e1
    style D fill:#e1ffe1
    style E fill:#ffcccc
```

```js
// Setup test data
appConfig = {
    "application": {
        "name": "BoxLang App",
        "version": "2.0.0",
        "features": {
            "caching": true,
            "logging": {
                "level": "INFO",
                "appenders": [ "console", "file" ]
            }
        }
    }
};

nav = dataNavigate( appConfig );

// Navigate to a specific section
loggingNav = nav.from( ["application", "features", "logging"] );

// Get values with defaults
logLevel = loggingNav.getOrDefault( "level", "DEBUG" );
println( "Log Level: #logLevel#" ); // "INFO"

// Check if values exist
if ( loggingNav.has( "appenders" ) ) {
    appenders = loggingNav.get( "appenders" );
    println( "Appenders: #appenders.toList()#" );
}
```

{% hint style="success" %}
**Chaining**: `from()` returns a new navigator scoped to the segment, and `ifPresent()` and `ifPresentOrElse()` return the navigator, so you can chain calls: `dataNavigate( data ).from( "a.b" ).getOrDefault( "c", default )`. Each `from()` starts at the current segment, so `from( "a" ).from( "b" )` reaches the same segment as `from( "a.b" )`.
{% endhint %}

## JSONPath-Style Path Expressions

{% hint style="info" %}
**Since BoxLang 1.14.0**. JSONPath-style expression support is available in `get()`, `getOrDefault()`, `getOrThrow()`, the typed getters, `has()`, `query()` and `from()`.
{% endhint %}

In addition to variadic-key navigation, DataNavigator supports JSONPath-style expressions in `get()`, `getOrDefault()`, `getOrThrow()`, the typed getters, `has()`, `query()` and `from()`. These expressions let you navigate nested data using a compact string syntax with dot notation, array indexing, recursive descent, wildcards, slices, and filters.

When a single string argument contains `.` or `[`, it is treated as a path expression. Plain keys without these characters and multi-argument calls use the original variadic-key behavior unchanged.

### Expression Syntax Reference

| Syntax | Description | Example | Matches |
|--------|-------------|---------|---------|
| **Dot notation** | Navigate nested object keys | `boxlang.settings.hello` | Value at `{ boxlang: { settings: { hello: ... } } }` |
| **Array index** | Access a 1-based array element | `keywords[1]` | First element of `keywords` array |
| **Recursive descent** | Find the first matching key anywhere in the tree | `..hello` | Any `hello` key at any nesting depth |
| | Recursive descent with filtering | `..items[?(@.active)].name` | All `name` values of items that have an `active` key |
| **Wildcard `*`** | Match all struct values | `boxlang.settings.*` | All values in the `settings` struct |
| | Match all array elements | `keywords[*]` | Every element in the `keywords` array |
| **Slice `[n:m]`** | 1-based inclusive range of array elements | `keywords[1:2]` | First two elements |
| | Open-ended slice | `keywords[2:]` | From index 2 to end |
| **Filter `[?()]`** | Match array elements by condition | `items[?(@.active == true)]` | All items where `active` is `true` |
| | Filter with existence check | `items[?(@.email)]` | Items that have an `email` key (any value) |
| | Filter with missing-key check | `items[?(!@.email)]` | Items that have no `email` key |
| | Combined conditions | `items[?(@.active == true && @.priority > 2)]` | Items matching both conditions (`&&`), or either one (`\|\|`) |
| | Combined filter + key | `items[?(@.active == true)].name` | Names of active items |
| **Whitespace tolerance** | Leading/trailing/separator-adjacent whitespace ignored | `..hello`, `keywords [ * ]` | Same as `..hello`, `keywords[*]` |

{% hint style="warning" %}
**Single vs. multiple results**: `get()`, `getOrDefault()`, `getOrThrow()` and the typed getters return one value, so they only support dot notation, array indexes and recursive descent (first match). A path that contains a wildcard, slice, or filter returns `null` from `get()`. Use `query()` to collect those results, or `has()` to check whether anything matches.
{% endhint %}

### Basic Path Expressions

```js
nav = dataNavigate( config );

// Dot notation for nested structs
nav.get( "boxlang.settings.hello" );   // "luis"

// 1-based array indexing
nav.get( "keywords[1]" );              // "test"
nav.get( "keywords[2]" );              // "example"

// Recursive descent — finds first match anywhere in the tree
nav.get( "..hello" );                  // "luis"
nav.has( "..hello" );                  // true

// Whitespace tolerant — all equivalent
nav.get( "..hello" );                  // "luis"
nav.get( "   ..hello" );               // "luis"
nav.get( "..hello   " );               // "luis"
nav.get( "boxlang . settings . hello" ); // "luis"
```

### Wildcard Expressions

```js
nav = dataNavigate( config );

// Wildcard on struct values: returns all values in the struct
nav.query( "boxlang.settings.*" );     // [ "luis" ]
nav.get( "boxlang.settings.*" );       // null: get() does not expand wildcards

// Wildcard on array — returns every element
nav.query( "keywords[*]" );            // [ "test", "example" ]

// Wildcard combined with deeper keys
nav.query( "modules[*].name" );        // all module name values
```

### Array Slicing

```js
nav = dataNavigate( {
    primes: [ 2, 3, 5, 7, 11, 13, 17, 19 ]
} );

// 1-based inclusive slice
nav.query( "primes[1:3]" );          // [ 2, 3, 5 ]

// Single-element slice
nav.query( "primes[2:2]" );          // [ 3 ]

// Open-ended slices
nav.query( "primes[5:]" );           // [ 11, 13, 17, 19 ]
nav.query( "primes[:3]" );           // [ 2, 3, 5 ]

// get() does not expand slices
nav.get( "primes[1:3]" );            // null

// Slice with JSONPath wildcard after
nav.query( "orders[*].items[1:2]" ); // first 2 items from every order
```

### Filter Expressions

{% hint style="success" %}
Filters use `@` to reference the current array element. A condition is `@.key op value` with the operators `==`, `!=`, `>`, `<`, `>=`, `<=`, a bare `@.key` (the key exists, whatever its value) or `!@.key` (the key does not exist). `@.key` is a single key of the element (no nested paths). Join conditions with `&&` and `||`: `&&` binds tighter than `||`, and parentheses are not supported. Operators and `&&` / `||` inside a quoted value are plain text. An element that lacks the key never passes a comparison, including `!=`. Filters only apply to arrays of structs.
{% endhint %}

```js
nav = dataNavigate( {
    items: [
        { name: "alpha",   active: true,  priority: 1, tags: [ "a", "b" ] },
        { name: "beta",    active: false, priority: 3, tags: [ "c" ] },
        { name: "gamma",   active: true,  priority: 5, tags: [ "a", "d" ] },
        { name: "delta",   active: false, priority: 2, tags: [] }
    ]
} );

// Equality filter
nav.query( "items[?(@.active == true)]" );
// [ { name: "alpha", ... }, { name: "gamma", ... } ]

// Numeric comparison
nav.query( "items[?(@.priority > 2)]" );
// [ { name: "beta", ... }, { name: "gamma", ... } ]

// Not equal: the opposite of == (numbers and strings)
nav.query( "items[?(@.priority != 3)].name" );
// [ "alpha", "gamma", "delta" ]
nav.query( "items[?(@.name != 'beta')].name" );
// [ "alpha", "gamma", "delta" ]

// Combine conditions: && binds tighter than ||
nav.query( "items[?(@.active == true && @.priority > 2)].name" );
// [ "gamma" ]
nav.query( "items[?(@.priority == 1 || @.priority == 2)].name" );
// [ "alpha", "delta" ]
nav.query( "items[?(@.active == false || @.priority > 4 && @.tags)].name" );
// [ "beta", "gamma", "delta" ]

// Existence check: matches if the key exists, whatever its value
nav.query( "items[?(@.tags)].name" );
// [ "alpha", "beta", "gamma", "delta" ] (delta's empty tags array still counts)

// Missing-key check, and a missing key never passes a comparison
nav.query( "items[?(!@.owner)].name" );
// [ "alpha", "beta", "gamma", "delta" ]
nav.query( "items[?(@.owner != 'luis')].name" );
// []

// Filter + key extraction
nav.query( "items[?(@.active == true)].name" );
// [ "alpha", "gamma" ]

// No matches returns an empty array
nav.query( "items[?(@.priority > 50)]" );
// []

// get() does not evaluate filters; take the first query() result instead
nav.get( "items[?(@.active == true)]" );            // null
nav.query( "items[?(@.active == true)]" )[ 1 ];     // { name: "alpha", ... }
```

### Recursive Descent Patterns

```js
nav = dataNavigate( {
    api: {
        v1: {
            endpoints: {
                users: { id: "users-v1", active: true },
                orders: { id: "orders-v1", active: false }
            }
        },
        v2: {
            endpoints: {
                users: { id: "users-v2", active: true },
                products: { id: "products-v2", active: true }
            }
        }
    }
} );

// Find first matching key anywhere in the tree
nav.get( "..users" );
// { id: "users-v1", active: true }  — first match (v1)

// Find ALL matching keys anywhere in the tree
nav.query( "..users" );
// [ { id: "users-v1", ... }, { id: "users-v2", ... } ]

// Collect every value of a key anywhere in the tree
nav.query( "..active" );
// [ true, false, true, true ]

// Deep search for a specific key
nav.has( "..products" );    // true
nav.get( "..products" );    // { id: "products-v2", active: true }
```

### Path Expressions in `from()`

`from()` accepts a single path expression as well as plain keys. A path that reaches a missing or `null` value gives an empty navigator; a path that reaches a value that is not a struct throws `The requested segment is not a Struct, but a [...]`.

```js
nav = dataNavigate( {
    app: {
        modules: {
            auth: { enabled: true, version: "2.1" },
            cache: { enabled: false, version: "1.0" }
        }
    }
} )

// A dot path
authNav = nav.from( "app.modules.auth" )
authNav.get( "enabled" )   // true
authNav.get( "version" )   // "2.1"

// One argument per key, or an array of keys, works too
authNav = nav.from( "app", "modules", "auth" )
authNav = nav.from( ["app", "modules", "auth"] )

// Recursive descent: the first "cache" key anywhere in the tree
nav.from( "..cache" ).get( "version" )   // "1.0"

// Missing paths give an empty navigator
nav.from( "app.missing" ).isEmpty()      // true
```

## 🧭 Core Navigation Methods

### `from( key1, key2, ... ):Navigator` / `from( [key1, key2, ...] ):Navigator`

Return a new navigator scoped to a nested segment of the data. The new navigator's `get()`, `has()` and other read methods resolve keys relative to that segment, and the navigator you called `from()` on is unchanged. The path starts at the current segment, so `from()` calls chain. Pass one argument per key, an array of keys, or a single path expression (a string that contains `.` or `[`).

```js
// Single-level navigation
userNav = dataNavigate( userData ).from( "profile" )
dbNav = dataNavigate( config ).from( "database" )

// Multi-level navigation (a path expression, variadic keys or an array of keys)
loggingNav = dataNavigate( config ).from( "application.features.logging" )
loggingNav = dataNavigate( config ).from( "application", "features", "logging" )
loggingNav = dataNavigate( config ).from( ["application", "features", "logging"] )

// Chained calls continue from the current segment
appNav = dataNavigate( config ).from( "application" )
loggingNav = appNav.from( "features" ).from( "logging" )
appNav.get( "name" )                  // appNav still points at "application"

// Safe navigation - the segment is empty if the path doesn't exist
missingNav = dataNavigate( config ).from( ["nonexistent", "path"] )
println( missingNav.isEmpty() ) // true
```

{% hint style="warning" %}
**Type Safety**: The `from()` method requires the target to be a struct/map. If you navigate to a non-struct value (like a string or number), it throws a `BoxRuntimeException`: `The requested segment is not a Struct, but a [String]`.
{% endhint %}

### `has( key ):boolean` / `has( [key1, key2, ...] ):boolean`

Check if a key or nested path exists in the current segment. Since BoxLang 1.14.0, `has()` supports JSONPath-style path expressions including dot notation, array indexing, recursive descent, wildcards, slices, and filters.

```js
nav = dataNavigate( config );

// Check single key
hasDatabase = nav.has( "database" );        // true/false

// Check nested path (variadic)
hasSSLConfig = nav.has( ["database", "ssl", "enabled"] );

// JSONPath-style path expressions
nav.has( "boxlang.settings.hello" );            // true
nav.has( "..hello" );                           // true - recursive descent
nav.has( "keywords[*]" );                       // true - wildcard
nav.has( "keywords[1:2]" );                     // true - slice
nav.has( "items[?(@.active == true)]" );        // true - filter
nav.has( "items[?(@.active == true)].name" );   // true - filter + key
nav.has( "settings.nullable" );                 // true, even when value is null

// A key before the last one that is not a struct ends the path
nav.has( "name", "first" );                     // false when name is a string

// Use in conditionals
if ( nav.has( ["features", "caching"] ) ) {
    setupCaching();
}

// Combined with from()
cacheNav = nav.from( "cache" );
if ( cacheNav.has( ["redis", "host"] ) ) {
    connectToRedis( cacheNav.get( ["redis", "host"] ) );
}
```

### `isEmpty():boolean` / `isPresent():boolean`

Check if the current segment is empty or has data.

```js
nav = dataNavigate( config );

// Check current segment
userNav = nav.from( "users" );
if ( userNav.isPresent() ) {
    println( "Users section exists and has data" );
}

if ( userNav.isEmpty() ) {
    println( "Users section is empty or doesn't exist" );
    useDefaultUsers();
}

// Common pattern: Check before processing
cacheNav = nav.from( "cache" );
if ( cacheNav.isPresent() ) {
    configureCaching( cacheNav );
} else {
    disableCaching();
}
```

## 🎯 Data Extraction Methods

### `get( key1, key2, ... ):Object` / `get( [key1, key2, ...] ):Object`

Get a value from the data structure using nested keys. Returns the value, or `null` if it is not found. To fall back to a default value, use `getOrDefault()`.

Since BoxLang 1.14.0, when called with a **single string containing `.` or `[`**, it is treated as a JSONPath-style path expression supporting dot notation, array indexing, and recursive descent (first match). Wildcards, slices, and filters return `null` from `get()`; use `query()` for those. Plain keys without these characters and multi-argument calls use the original variadic-key behavior unchanged.

{% hint style="warning" %}
**Defaults go through `getOrDefault()`**: from BoxLang code, a second argument to `get()` or a typed getter is treated as another nested key, not a default. `nav.get( "timeout", 30 )` looks up the path `timeout` then `30` and returns `null`, and `nav.get( ["a", "b"], 30 )` throws an error. Write `nav.getOrDefault( "timeout", 30 )` instead.
{% endhint %}

```js
nav = dataNavigate( appConfig );

// Single key
appName = nav.get( "name" )                    // Raw value or null

// Nested keys (variadic path navigation)
dbHost = nav.get( "database", "host" )           // Traverse nested structure
dbHost = nav.get( ["database", "host"] )         // Same, with an array of keys
sslEnabled = nav.get( ["database", "ssl", "enabled"] )
nav.get( "name", "first" )                       // null when name is a string, not a struct

// JSONPath-style path expressions (single string with dots/brackets)
dotPath = nav.get( "boxlang.settings.hello" )  // "luis"
arrayItem = nav.get( "keywords[1]" )           // 1-based index
recursive = nav.get( "..hello" )               // Deep search, first match

// With a default value, use getOrDefault()
timeout = nav.getOrDefault( "application.timeout", 30 )
apiUrl = nav.getOrDefault( "api.baseUrl", "https://api.example.com" )

// Complex types work too (automatic casting)
dbConfig = nav.get( "database" )               // Returns struct
serverList = nav.get( "servers" )              // Returns array
```

{% hint style="success" %}
**Dynamic Typing**: BoxLang's dynamic nature means `get()` automatically handles type conversions. Maps become Structs, Lists become Arrays. You usually don't need the typed getters unless you need explicit casting.
{% endhint %}

### `getOrDefault( key, defaultValue ):Object`

{% hint style="info" %}
**Since BoxLang 1.14.0**. Complements `getOrThrow()` for safe navigation with explicit fallbacks.
{% endhint %}

Get a value from the data structure or return the provided default if the key doesn't exist or its value is `null`. Unlike `get()`, which returns `null`, `getOrDefault()` always falls back to the default you pass. The key is a single key or a path expression string; for nested keys, use a dot path such as `"database.host"` (an array of keys is not accepted).

```js
nav = dataNavigate( appConfig );

// Single key with default
timeout = nav.getOrDefault( "timeout", 30 )                          // 30 if missing
retries = nav.getOrDefault( "retries", 3 )                           // 3 if missing

// Nested paths with default (dot paths)
dbHost = nav.getOrDefault( "database.host", "localhost" )            // "localhost" if missing
maxPool = nav.getOrDefault( "database.pool.max", 10 )                // 10 if missing

// Other path expressions also work
firstUser = nav.getOrDefault( "users[1].name", "Unknown" )           // "Unknown" if missing
```

{% hint style="success" %}
**Why `getOrDefault`?** Use `get()` when you want to check for `null` yourself, `getOrThrow()` when the value must exist, and `getOrDefault()` when you want a clean one-liner with a guaranteed fallback value.
{% endhint %}

```js
// Comparison of retrieval styles
nav = dataNavigate( config );

// get() returns null, you handle the check
port = nav.get( "port" )
if ( isNull( port ) ) {
    port = 8080
}

// getOrDefault() is a one-liner with a fallback
port = nav.getOrDefault( "port", 8080 )

// getOrThrow() fails fast for required config
port = nav.getOrThrow( "port" )
```

### `getOrThrow( key1, key2, ... ):Object` / `getOrThrow( [key1, key2, ...] ):Object`

Get a value or throw a `BoxRuntimeException` if the key doesn't exist. The message shows the keys joined with dots, for example `The key [api.key] does not exist in the json contents. Top level keys are: [...]`. Use for required configuration.

```js
nav = dataNavigate( config );

// Required configuration - throws if missing
apiKey = nav.getOrThrow( "api", "key" );
dbHost = nav.getOrThrow( "database", "host" );
secretToken = nav.getOrThrow( "security", "token" );

// Use in initialization where missing config should fail fast
function initializeApp( configPath ) {
    nav = dataNavigate( configPath );

    // These MUST exist or app won't start
    appName = nav.getOrThrow( "app", "name" );
    version = nav.getOrThrow( "app", "version" );
    environment = nav.getOrThrow( "app", "environment" );

    return { appName, version, environment };
}
```

{% hint style="danger" %}
**Fail Fast**: Use `getOrThrow()` for critical configuration that must exist. This prevents runtime errors later and makes configuration requirements explicit.
{% endhint %}

### Typed Getter Methods

For explicit type conversion, use typed getters. Each method casts the value to the specified type. They accept the same keys as `get()`: a single key or path expression, several nested keys, or an array of keys. If the value is missing, the cast fails and the method throws (for example, `Can't cast null to a string.`). A value that cannot be converted also throws, for example `getAsBoolean()` on the string `"x"`.

| Method | Return Type | Purpose |
|--------|-------------|---------|
| `getAsString( key1, key2, ... )` | String | Cast to string |
| `getAsBoolean( key1, key2, ... )` | Boolean | Cast to boolean |
| `getAsInteger( key1, key2, ... )` | Integer | Cast to integer (32-bit) |
| `getAsLong( key1, key2, ... )` | Long | Cast to long (64-bit) |
| `getAsDouble( key1, key2, ... )` | Double | Cast to double/decimal |
| `getAsDate( key1, key2, ... )` | DateTime | Cast to DateTime object |
| `getAsStruct( key1, key2, ... )` | IStruct | Cast to struct/map |
| `getAsArray( key1, key2, ... )` | Array | Cast to array |
| `getAsKey( key1, key2, ... )` | Key | Cast to Key object |

All typed getters also accept an array of keys, for example `getAsString( ["server", "name"] )`.

```js
nav = dataNavigate( serverConfig );

// Explicit type casting (the values must exist)
port = nav.getAsInteger( "server", "port" )            // integer
timeout = nav.getAsLong( "server.timeout" )            // long
loadFactor = nav.getAsDouble( "server", "loadFactor" ) // double
sslEnabled = nav.getAsBoolean( "server", "ssl" )       // true/false
lastUpdated = nav.getAsDate( "server", "lastUpdated" ) // DateTime

// Complex types
dbConfig = nav.getAsStruct( "database" )               // IStruct
serverList = nav.getAsArray( "servers" )               // Array
keyName = nav.getAsKey( "keyField" )                   // Key object

// Useful when parsing configuration strings
// { "pool": { "max": "10" }, "retry": { "enabled": "yes" } }
maxConnections = nav.getAsInteger( "pool", "max" )     // Parses "10" to 10
retryEnabled = nav.getAsBoolean( "retry", "enabled" )  // Parses "yes" to true

// Typed value with a default: getOrDefault() plus a cast
port = nav.getOrDefault( "server.port", 8080 ) castAs "int"
```

{% hint style="info" %}
**When to Use Typed Getters**: Use typed getters when you need guaranteed type conversion (e.g., parsing string config values to numbers) or when working with APIs that expect specific types. Otherwise, `get()` is usually sufficient thanks to BoxLang's dynamic typing.
{% endhint %}

### `query( path ):Array`

Query the data structure using a path expression and return all matching values as an Array. Unlike `get()`, which returns a single value, `query()` fans out at wildcards, slices, and filters to collect every match. Null values that are explicitly reachable are preserved in the result. When nothing matches, `query()` returns an empty array.

```js
nav = dataNavigate( config );

// Single match is wrapped in an array
nav.query( "name" );                     // [ "BoxLang Test Module" ]

// Recursive descent collects all matches
nav.query( "..hello" );                  // [ "luis" ]

// Wildcard — all struct values or array elements
nav.query( "keywords[*]" );              // [ "test", "example" ]
nav.query( "boxlang.settings.*" );       // [ "luis" ]

// Slice — 1-based inclusive range
nav.query( "keywords[1:2]" );            // [ "test", "example" ]

// Filter — only elements matching the condition
nav.query( "items[?(@.active == true)]" );
// Result:
// [
//   { "name": "alpha", "active": true },
//   { "name": "gamma", "active": true }
// ]

// Null values are preserved
nav.query( "settings.nullable" );        // [ null ]

// No match returns an empty array
nav.query( "missing.key" );              // []
```

### `getByKey( key ):Object`

Get a value by exact key lookup — dots and brackets are treated as literal characters, not path separators. Use this when your data contains keys like `"value.sep"`.

```js
nav = dataNavigate( {
    "value.sep": "root",
    "settings": { "value.sep": "nested" }
} );

nav.getByKey( "value.sep" );                    // "root"
nav.from( "settings" ).getByKey( "value.sep" ); // "nested"
nav.getByKey( "settings.value.sep" );           // null (exact key lookup only)

// Compare with get(), which splits on every dot:
nav.get( "settings.value.sep" );                // null (looks for settings > value > sep)
```

### `hasByKey( key ):boolean`

Check if an exact key exists, treating dots and brackets as literal characters.

```js
nav = dataNavigate( {
    "value.sep": "root",
    "settings": { "value.sep": "nested" }
} );

nav.hasByKey( "value.sep" );                    // true
nav.from( "settings" ).hasByKey( "value.sep" ); // true
nav.hasByKey( "settings.value.sep" );           // false (exact key doesn't exist)
```

## 🎭 Conditional Processing

### `ifPresent( key, consumer ):Navigator`

Execute a function if a key exists in the current segment, passing it that key's value. The key is an exact key, like `hasByKey()`: dots and brackets are literal characters, not a path expression. Returns the navigator for chaining. The examples use closures (`=>`) because they call functions defined outside the callback.

```js
nav = dataNavigate( userProfile );

// Execute if key exists
nav.ifPresent( "email", ( email ) => {
    println( "User email: #email#" );
    sendWelcomeEmail( email );
} );

// Process optional configuration
nav.ifPresent( "analytics", ( analyticsConfig ) => {
    enableAnalytics( analyticsConfig );
    println( "Analytics enabled" );
} );

// Chain multiple conditional checks
nav
    .ifPresent( "email", ( email ) => sendEmail( email ) )
    .ifPresent( "phone", ( phone ) => sendSMS( phone ) )
    .ifPresent( "pushToken", ( token ) => sendPush( token ) );
```

### `ifPresentOrElse( key, consumer, orElseAction ):Navigator`

Execute a function if an exact key exists (passing it that key's value), otherwise execute an alternative action. As with `ifPresent()`, the key is not parsed as a path expression.

```js
nav = dataNavigate( userProfile );

// Execute with fallback
nav.ifPresentOrElse(
    "phone",
    ( phone ) => {
        println( "Calling: #phone#" );
        makePhoneCall( phone );
    },
    () => {
        println( "No phone number available" );
        sendEmailInstead();
    }
);

// Configuration with fallback
nav.ifPresentOrElse(
    "cache",
    ( cacheConfig ) => setupCaching( dataNavigate( cacheConfig ) ),
    () => {
        println( "No cache configuration, using defaults" );
        setupDefaultCaching();
    }
);

// Notification strategy
nav.ifPresentOrElse(
    "preferredContact",
    ( method ) => contactVia( method ),
    () => useDefaultContactMethod()
);
```

{% hint style="success" %}
**Fluent Conditionals**: Both methods return the navigator, allowing you to chain multiple conditional operations together for clean, readable code.
{% endhint %}

### Practical Examples

#### Configuration Management

```javascript
// Load application configuration
function loadAppConfig( configPath ) {
    var nav = dataNavigate( configPath )

    return {
        "appName": nav.getOrDefault( "app.name", "Unknown App" ),
        "version": nav.getOrDefault( "app.version", "1.0.0" ),
        "debug": nav.getOrDefault( "app.debug", false ),
        "database": {
            "host": nav.getOrDefault( "database.host", "localhost" ),
            "port": nav.getOrDefault( "database.port", 5432 ),
            "ssl": nav.getOrDefault( "database.ssl", true )
        },
        "cache": {
            "enabled": nav.getOrDefault( "cache.enabled", true ),
            "provider": nav.getOrDefault( "cache.provider", "memory" ),
            "ttl": nav.getOrDefault( "cache.ttl", 3600 )
        }
    }
}

// Usage
appConfig = loadAppConfig( "/app/config.json" )
println( "Starting " & appConfig.appName & " v" & appConfig.version )
```

#### API Response Processing

```javascript
// Process API response data
function processUserData( apiResponse ) {
    var nav = dataNavigate( apiResponse )
    var users = [ ]

    // Check if response is successful
    if ( nav.getOrDefault( "success", false ) ) {
        // Navigate to user data
        var userNav = nav.from( ["data", "users"] )

        if ( userNav.isPresent() ) {
            var userArray = userNav.getOrDefault( "items", [ ] )

            for ( var userData in userArray ) {
                var userDataNav = dataNavigate( userData )

                users.append( {
                    "id": userDataNav.get( "id" ),
                    "name": userDataNav.getOrDefault( "profile.fullName", "Unknown" ),
                    "email": userDataNav.get( "contact", "email" ),
                    "active": userDataNav.getOrDefault( "status.active", false ),
                    "lastLogin": userDataNav.get( "activity", "lastLogin" )
                } )
            }
        }
    }

    return users
}

// Usage with API response
apiResponse = '
{
    "success": true,
    "data": {
        "users": {
            "items": [
                {
                    "id": "123",
                    "profile": {"fullName": "Alice Johnson"},
                    "contact": {"email": "alice@example.com"},
                    "status": {"active": true},
                    "activity": {"lastLogin": "2024-01-15T10:30:00Z"}
                }
            ]
        }
    }
}
'

users = processUserData( apiResponse )
```

#### Feature Flag Management

```javascript
// Feature flag configuration
function createFeatureManager( configData ) {
    var nav = dataNavigate( configData )

    return {
        "isEnabled": ( feature ) => {
            return nav.getOrDefault( "features.#feature#.enabled", false )
        },

        "getConfig": ( feature ) => {
            var featureNav = nav.from( "features", feature )
            if ( featureNav.isEmpty() ) {
                return { }
            }

            return {
                "enabled": featureNav.getOrDefault( "enabled", false ),
                "rolloutPercent": featureNav.getOrDefault( "rollout", 100 ),
                "environments": featureNav.getOrDefault( "environments", [ ] ),
                "config": featureNav.getOrDefault( "config", { } )
            }
        },

        "shouldShowForUser": ( feature, userID ) => {
            var config = this.getConfig( feature )
            if ( !config.enabled ) return false

            // Simple hash-based rollout
            var userHash = hash( userID ).left( 2 ).parseInt( 16 )
            return ( userHash % 100 ) < config.rolloutPercent
        }
    }
}

// Usage
featureConfig = '
{
    "features": {
        "newDashboard": {
            "enabled": true,
            "rollout": 50,
            "environments": ["staging", "production"]
        },
        "betaFeature": {
            "enabled": false
        }
    }
}
'

features = createFeatureManager( featureConfig )

if ( features.isEnabled( "newDashboard" ) ) {
    println( "New dashboard is enabled" )
}
```

#### Database Configuration

```javascript
// Multi-environment database configuration
function getDatabaseConfig( environment = "development" ) {
    var nav = dataNavigate( "/config/database.json" )
    var envNav = nav.from( ["environments", environment] )

    // Fallback to default if environment not found
    if ( envNav.isEmpty() ) {
        envNav = nav.from( "environments", "default" )
    }

    var config = {
        "driver": envNav.getOrDefault( "driver", "mysql" ),
        "host": envNav.getOrDefault( "host", "localhost" ),
        "port": envNav.getOrDefault( "port", 3306 ),
        "database": envNav.getOrDefault( "database", "myapp" ),
        "username": envNav.getOrDefault( "username", "root" ),
        "password": envNav.getOrDefault( "password", "" ),
        "ssl": envNav.getOrDefault( "ssl", false ),
        "pooling": {
            "enabled": envNav.getOrDefault( "pool.enabled", true ),
            "maxConnections": envNav.getOrDefault( "pool.max", 10 ),
            "timeout": envNav.getOrDefault( "pool.timeout", 30 )
        }
    }

    // Apply global settings (from() returns a new navigator, so envNav is unchanged)
    var globalNav = nav.from( "global" )
    if ( globalNav.isPresent() ) {
        config.charset = globalNav.getOrDefault( "charset", "utf8" )
        config.timezone = globalNav.getOrDefault( "timezone", "UTC" )
    }

    return config
}

// Usage
dbConfig = getDatabaseConfig( "production" )
```

#### Log Configuration Processing

```javascript
// Parse logging configuration
function setupLogging( logConfigPath ) {
    var nav = dataNavigate( logConfigPath )
    var loggers = [ ]

    // Get global log level
    var globalLevel = nav.getOrDefault( "logging.level", "INFO" )

    // Process appenders
    var appendersNav = nav.from( ["logging", "appenders"] )
    if ( appendersNav.isPresent() ) {

        // Console appender
        appendersNav.ifPresent( "console", ( consoleConfig ) => {
            var consoleNav = dataNavigate( consoleConfig )
            loggers.append( {
                "type": "console",
                "level": consoleNav.getOrDefault( "level", globalLevel ),
                "pattern": consoleNav.getOrDefault( "pattern", "%d{yyyy-MM-dd HH:mm:ss} - %m%n" ),
                "colored": consoleNav.getOrDefault( "colored", true )
            } )
        } )

        // File appender
        appendersNav.ifPresent( "file", ( fileConfig ) => {
            var fileNav = dataNavigate( fileConfig )
            loggers.append( {
                "type": "file",
                "level": fileNav.getOrDefault( "level", globalLevel ),
                "path": fileNav.getOrDefault( "path", "/logs/app.log" ),
                "maxSize": fileNav.getOrDefault( "maxSize", "10MB" ),
                "maxFiles": fileNav.getOrDefault( "maxFiles", 5 )
            } )
        } )
    }

    return loggers
}
```

### Error Handling and Validation

#### Safe Navigation Patterns

```javascript
// Safe navigation with validation
function getSecureConfig( configPath ) {
    try {
        var nav = dataNavigate( configPath )

        // Validate required sections exist
        if ( !nav.has( "security" ) ) {
            throw( type: "ConfigurationError", message: "Security configuration missing" )
        }

        var secNav = nav.from( "security" )

        return {
            "encryption": {
                "algorithm": secNav.getOrThrow( "encryption", "algorithm" ),
                "keyLength": secNav.getOrDefault( "encryption.keyLength", 256 ) // Keep as number
            },
            "authentication": {
                "provider": secNav.getOrDefault( "auth.provider", "local" ),
                "timeout": secNav.getOrDefault( "auth.timeout", 3600 ) // Keep as number
            }
        }

    } catch ( any e ) {
        writeLog( "Failed to load security config: " & e.message, "error" )
        return getDefaultSecurityConfig()
    }
}

function getDefaultSecurityConfig() {
    return {
        "encryption": {
            "algorithm": "AES",
            "keyLength": 256
        },
        "authentication": {
            "provider": "local",
            "timeout": 3600
        }
    }
}
```

#### Graceful Degradation

```javascript
// Load configuration with graceful fallbacks
function loadConfigWithFallbacks( primaryPath, fallbackPath ) {
    var config = { }

    // Try primary configuration
    try {
        var primaryNav = dataNavigate( primaryPath )
        config = extractConfig( primaryNav )
        println( "Loaded primary configuration from: " & primaryPath )
    } catch ( any e ) {
        writeLog( "Primary config failed: " & e.message, "warn" )

        // Try fallback configuration
        try {
            var fallbackNav = dataNavigate( fallbackPath )
            config = extractConfig( fallbackNav )
            println( "Loaded fallback configuration from: " & fallbackPath )
        } catch ( any e2 ) {
            writeLog( "Fallback config failed: " & e2.message, "error" )
            config = getHardcodedDefaults()
            println( "Using hardcoded default configuration" )
        }
    }

    return config
}

function extractConfig( nav ) {
    return {
        "app": nav.getOrDefault( "name", "DefaultApp" ),
        "port": nav.getOrDefault( "server.port", 8080 ),
        "debug": nav.getOrDefault( "debug", false )
    }
}
```

<details>

<summary>Advanced Patterns</summary>

#### Configuration Inheritance

```javascript
// Implement configuration inheritance
function buildInheritedConfig( environment ) {
    var nav = dataNavigate( "/config/app.json" )
    var config = { }

    // Start with base configuration
    var baseNav = nav.from( "base" )
    if ( baseNav.isPresent() ) {
        config = extractAllSettings( baseNav )
    }

    // Apply environment-specific overrides
    var envNav = nav.from( ["environments", environment] )
    if ( envNav.isPresent() ) {
        var envConfig = extractAllSettings( envNav )
        config = mergeConfigs( config, envConfig )
    }

    return config
}

function mergeConfigs( base, override ) {
    // Simple merge - in practice you'd want deep merging
    var merged = duplicate( base )
    for ( var key in override ) {
        merged[ key ] = override[ key ]
    }
    return merged
}
```

#### Dynamic Configuration Validation

```javascript
// Validate configuration structure
function validateConfig( configData ) {
    var nav = dataNavigate( configData )
    var errors = [ ]

    // Required fields
    var required = [
        [ "app", "name" ],
        [ "app", "version" ],
        [ "database", "host" ]
    ]

    for ( var path in required ) {
        if ( !nav.has( path ) ) {
            errors.append( "Missing required field: " & path.toList( "." ) )
        }
    }

    // Type validations
    nav.ifPresent( "server", ( serverConfig ) => {
        var serverNav = dataNavigate( serverConfig )
        var port = serverNav.get( "port" )

        if ( port != null && ( !isNumeric( port ) || port <= 0 || port > 65535 ) ) {
            errors.append( "Invalid port number: " & port )
        }
    } )

    return {
        "valid": errors.isEmpty(),
        "errors": errors
    }
}
```

</details>

<details open>

<summary>💡 Best Practices</summary>

### 1. Use Meaningful Defaults

Always provide sensible defaults for optional configuration values with `getOrDefault()`.

```js
// ✅ Good: Provides complete default configuration
serverConfig = nav.getOrDefault( "server", {
    "host": "localhost",
    "port": 8080,
    "ssl": false,
    "timeout": 30,
    "maxConnections": 100
} )

// ✅ Good: Individual defaults for each value
host = nav.getOrDefault( "server.host", "localhost" )
port = nav.getOrDefault( "server.port", 8080 )
ssl = nav.getOrDefault( "server.ssl", false )
```

### 2. Validate Critical Configuration

Use `getOrThrow()` for required configuration that must exist.

```js
// ✅ Good: Fail fast on missing critical config
apiKey = nav.getOrThrow( "api", "key" );
dbHost = nav.getOrThrow( "database", "host" );
secretToken = nav.getOrThrow( "security", "token" );

// ❌ Avoid: Silent failures on critical config
apiKey = nav.get( ["api", "key"] ); // Returns null, error happens later
```

### 3. Leverage Dynamic Typing

BoxLang automatically handles type conversions with `get()` and `getOrDefault()`. Use typed getters only when needed.

```js
// ✅ Good: Simple get() / getOrDefault() for most cases (dynamic typing handles it)
enabled = nav.getOrDefault( "feature.enabled", false )      // boolean
maxRetries = nav.getOrDefault( "http.maxRetries", 3 )       // number
serverName = nav.getOrDefault( "server.name", "default" )   // string
dbConfig = nav.get( "database" )                           // struct

// ⚠️ Only use typed getters when you need explicit casting
port = nav.getAsInteger( "server", "port" )   // Parses a string "8080" to 8080
```

### 4. Check Sections Before Processing

Use `isPresent()` / `isEmpty()` to check if a section exists before working with it.

```js
// ✅ Good: Check before processing
cacheNav = nav.from( "cache" )
if ( cacheNav.isPresent() ) {
    setupCaching( cacheNav )
} else {
    println( "No cache configuration, using defaults" )
    useDefaultCaching()
}

// ✅ Good: Use ifPresent for conditional setup
nav.ifPresent( "analytics", ( config ) => {
    enableAnalytics( dataNavigate( config ) )
} )
```

### 5. Use Conditional Methods for Optional Features

Leverage `ifPresent()` and `ifPresentOrElse()` for clean conditional logic.

```js
// ✅ Good: Clean conditional processing
nav
    .ifPresent( "email", ( email ) => sendEmail( email ) )
    .ifPresent( "sms", ( phone ) => sendSMS( phone ) )
    .ifPresent( "push", ( token ) => sendPush( token ) )

// ✅ Good: With fallback
nav.ifPresentOrElse(
    "customLogger",
    ( config ) => setupCustomLogger( config ),
    () => setupDefaultLogger()
)
```

### 6. Structure Navigation Logically

Navigate to sections once and reuse the navigator.

```js
// ✅ Good: Navigate once, reuse
dbNav = nav.from( ["database", "connection"] )
host = dbNav.getOrDefault( "host", "localhost" )
port = dbNav.getOrDefault( "port", 5432 )
maxPool = dbNav.getOrDefault( "pool.max", 10 )

// ❌ Avoid: Repeating the full path
host = nav.getOrDefault( "database.connection.host", "localhost" )
port = nav.getOrDefault( "database.connection.port", 5432 )
maxPool = nav.getOrDefault( "database.connection.pool.max", 10 )
```

### 7. Log Configuration Decisions

Log when using fallbacks or defaults for troubleshooting.

```js
// ✅ Good: Log configuration decisions
timeout = nav.get( "api", "timeout" )
if ( isNull( timeout ) ) {
    timeout = 30
    println( "No API timeout configured, using default: 30s" )
}

// ✅ Good: Use ifPresentOrElse with logging
nav.ifPresentOrElse(
    "redis",
    ( config ) => {
        println( "Using Redis configuration" )
        setupRedis( dataNavigate( config ) )
    },
    () => {
        println( "No Redis config, using in-memory cache" )
        setupMemoryCache()
    }
)
```

### 8. Handle Multiple Data Sources

Use try/catch for graceful fallbacks when loading from multiple sources.

```js
// ✅ Good: Graceful fallback chain
function loadConfig() {
    try {
        return dataNavigate( "/etc/app/config.json" );
    } catch ( any e ) {
        try {
            return dataNavigate( "/app/config/default.json" );
        } catch ( any e2 ) {
            return dataNavigate( getHardcodedDefaults() );
        }
    }
}
```

### 9. Validate Before Use

Combine navigators with validation for robust configuration loading.

```js
// ✅ Good: Validate required fields
function loadValidatedConfig( configPath ) {
    nav = dataNavigate( configPath );

    // Validate required sections exist
    if ( !nav.has( ["app", "name"] ) ) {
        throw( type="ConfigError", message="Missing app.name" );
    }
    if ( !nav.has( ["database", "host"] ) ) {
        throw( type="ConfigError", message="Missing database.host" );
    }

    return nav;
}
```

### 10. Keep Navigation Chains Readable

Reach a section with one path, then read keys relative to it.

```js
// ✅ Good: one from() call with a path, then read relative keys
featuresNav = nav.from( "application.features" )
cacheConfig = featuresNav.get( "caching" )

// ✅ Also good: chained from() calls continue from the current segment
cacheConfig = nav.from( "application" ).from( "features" ).get( "caching" )

// ✅ Also good: a single path expression
cacheConfig = nav.get( "application.features.caching" )
```

</details>

---

## 📋 Method Reference Summary

| Category | Method | Returns | Description |
|----------|--------|---------|-------------|
| **Navigation** | `from( key1, key2, ... )` / `from( path )` | Navigator | New navigator scoped to a nested segment, relative to the current segment (keys or one path expression) |
| | `from( [key1, key2, ...] )` | Navigator | New navigator scoped to a nested segment using an array of keys |
| | `has( key )` | boolean | Check if a key or path expression matches (supports JSONPath expressions since 1.14.0) |
| | `has( key1, key2, ... )` / `has( [key1, key2, ...] )` | boolean | Check if a nested path exists |
| | `hasByKey( key )` | boolean | Check if exact key exists, no path parsing (since 1.14.0) |
| | `isEmpty()` | boolean | Check if segment is empty |
| | `isPresent()` | boolean | Check if segment has data |
| **Retrieval** | `get( key )` | Object | Get a value or `null` (dot paths, indexes and recursive descent since 1.14.0) |
| | `get( key1, key2, ... )` / `get( [key1, key2, ...] )` | Object | Get a nested value or `null` |
| | `getOrDefault( key, defaultValue )` | Object | Get a value (single key or path expression) or return the default (since 1.14.0) |
| | `getOrThrow( key )` | Object | Get single key value or throw exception |
| | `getOrThrow( key1, key2, ... )` / `getOrThrow( [key1, key2, ...] )` | Object | Get nested value or throw exception |
| | `getByKey( key )` | Object | Get value by exact key lookup, no path parsing (since 1.14.0) |
| | `query( path )` | Array | Get all matching values as an array, empty if none (since 1.14.0) |
| | `getAsString( key1, key2, ... )` | String | Get value as string (throws if missing) |
| | `getAsBoolean( key1, key2, ... )` | Boolean | Get value as boolean (throws if missing) |
| | `getAsInteger( key1, key2, ... )` | Integer | Get value as integer (throws if missing) |
| | `getAsLong( key1, key2, ... )` | Long | Get value as long (throws if missing) |
| | `getAsDouble( key1, key2, ... )` | Double | Get value as double (throws if missing) |
| | `getAsDate( key1, key2, ... )` | DateTime | Get value as date (throws if missing) |
| | `getAsStruct( key1, key2, ... )` | IStruct | Get value as struct (throws if missing) |
| | `getAsArray( key1, key2, ... )` | Array | Get value as array (throws if missing) |
| | `getAsKey( key1, key2, ... )` | Key | Get value as Key object (throws if missing) |
| **Conditional** | `ifPresent( key, consumer )` | Navigator | Execute with the value if the exact key exists |
| | `ifPresentOrElse( key, consumer, orElse )` | Navigator | Execute with the value if the exact key exists, otherwise run the fallback |

---

## 🎓 Summary

Data Navigators offer a robust and fluent way to work with complex data structures in BoxLang. They eliminate common errors, provide excellent defaults, and make configuration management both safe and readable.

**Key Benefits:**

✅ **Safe Navigation** - No null pointer exceptions when traversing data
✅ **Dynamic Typing** - Automatic type conversion for most use cases
✅ **Fluent API** - Chainable methods that read naturally
✅ **Flexible Sources** - JSON files, strings, structures, and maps
✅ **Error Handling** - Graceful fallbacks (`getOrDefault()`) and strict access (`getOrThrow()`)
✅ **Conditional Processing** - Execute code only when data is present
✅ **JSONPath Expressions** - Compact string syntax: dot notation, array indexing, recursive descent (`..`), wildcards (`*`), slices (`[1:3]`), and filters (`[?(@.active)]`)
✅ **Exact-Key Access** - `getByKey()` / `hasByKey()` for keys containing dots or brackets
✅ **Multi-Result Queries** - `query()` returns all matching values as an array
✅ **Whitespace Tolerant** - Path expressions handle whitespace gracefully

Whether you're processing API responses, managing application configuration, or working with complex data structures, Data Navigators make your code more robust and maintainable.

{% hint style="success" %}
**Pro Tip**: Start using Data Navigators for all configuration loading and API response processing. Safe navigation and `getOrDefault()` fallbacks prevent entire classes of runtime errors.
{% endhint %}

---

## 🔗 Related Documentation

- [Structures](../structures.md) - Working with BoxLang structs
- [JSON](../json.md) - JSON parsing and serialization
- [Null and Nothingness](../null-and-nothingness.md) - Understanding null values
- [Attempts](./attempts.md) - Another pattern for safe value handling
- [Operators](../operators.md) - Elvis operator and safe navigation
