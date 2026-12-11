---
description: The core runtime allows you to build CLI scripting applications
icon: rectangle-terminal
---

# CLI Scripting

<figure><img src="../../.gitbook/assets/BL-CLI.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Looking for a real BoxLang CLI app to study and practice with? Check out [BoxLings](https://github.com/ortus-boxlang/boxlings), an interactive learning tool built in BoxLang.
{% endhint %}

BoxLang is a modern, dynamic scripting language built for more than just simple automation—it empowers you to create full-fledged, high-performance CLI applications with ease. Designed to run seamlessly on the JVM, BoxLang provides powerful scripting capabilities, a rich standard library, and first-class support for modular development.

Whether you're automating repetitive tasks, building interactive command-line tools, or developing complex CLI-driven workflows, BoxLang offers the flexibility, expressiveness, and performance you need. With intuitive syntax, robust error handling, and seamless integration with Java and other JVM-based technologies, BoxLang makes CLI scripting more efficient and enjoyable.

## BoxLang CLI Entry Points & Conventions

BoxLang supports multiple ways to execute code from the command line, making it a flexible tool for scripting, automation, and app development. Here’s a summary of the main entry points and conventions:

### File Execution

You can execute any supported file type directly:

- `*.bx` — BoxLang class with a `main()` method
- `*.bxs` — BoxLang script
- `*.bxm` — BoxLang template
- `*.cfs` / `*.cfm` — CFML script/template (requires `bx-compat-cfml` module)
- `*.sh` — Shebang script (with `#!/usr/bin/env boxlang`)

BoxLang will automatically detect and run the correct entry point, including shebang scripts and classes with a `main()` method.

## Script Files <a href="#execute-a-file-9" id="execute-a-file-9"></a>

With BoxLang, you can execute a few types of files right from any OS CLI by adding them as the second argument to our `boxlang`binary:

<table><thead><tr><th width="100">File</th><th width="100">OS<select><option value="3cJlLiaj5Xge" label="Windows" color="blue"></option><option value="HW3jPH5fCWIy" label="Mac + *Nix" color="blue"></option><option value="6Tg36nA4Yujw" label="All" color="blue"></option></select></th><th>Hint</th></tr></thead><tbody><tr><td>*.bx</td><td><span data-option="6Tg36nA4Yujw">All</span></td><td>BoxLang classes with a <code>main()</code>method</td></tr><tr><td>*.bxs</td><td><span data-option="6Tg36nA4Yujw">All</span></td><td>BoxLang scripts</td></tr><tr><td>*.bxm</td><td><span data-option="6Tg36nA4Yujw">All</span></td><td>BoxLang Templating Language</td></tr><tr><td>*.cfs</td><td><span data-option="6Tg36nA4Yujw">All</span></td><td>CFML scripts (If using the <code>bx-compat-cfml</code>module)</td></tr><tr><td>*.cfm</td><td><span data-option="6Tg36nA4Yujw">All</span></td><td>CFML templates (If using the <code>bx-compat-cfml</code>module)</td></tr><tr><td>*.sh</td><td><span data-option="HW3jPH5fCWIy">Mac + *Nix</span></td><td>Shebang scripts using <code>boxlang</code>as the environment</td></tr></tbody></table>

{% hint style="danger" %}
Please note that you will need the `bx-compat-cfml`module if you want to execute CFML scripts
{% endhint %}

Here are some examples of executing the files. Just pass in the file by relative or absolute path location.

{% tabs %}
{% tab title="Mac / *Unix" %}

```bash
boxlang task.bx
boxlang myscript.bxs
boxlang mytemplate.bxm

boxlang /full/path/to/test.bxs
boxlang /full/path/to/Task.bx
```

{% endtab %}

{% tab title="Windows" %}

```powershell
boxlang.bat task.bx
boxlang.bat myscript.bxs
boxlang.bat mytemplate.bxm
```

{% endtab %}

{% tab title="Jar" %}

```ruby
java -jar boxlang-1.0.0.jar task.bx
java -jar boxlang-1.0.0.jar /full/path/to/test.bxs
```

{% endtab %}
{% endtabs %}

## Other Scopes

Please note that you have access to other persistent scopes when building CLI applications:

- `application`- This scope lives as long as your application lives as well, but it is technically attached to an `Application.bx`file that activates framework capabilities for your application.
- `request`- A scope that matches a specific request for your application. We also get one per CLI app since there is no concept of sessions or user state. There is always only one request. It would be up to you to create a session-like mechanism if you need to persist state across multiple executions.
- `server` - A scope that lives as long as the CLI app is running. This is useful for storing global state or configuration that should persist across multiple requests or executions.

For CLI applications, we recommend you use the `server`or `request` scope for singleton persistence. Also note that you can use all the [caches](../configuration/caches.md) as well for persistence. You can use `application`scope if you have an `Application.bx.`

## Executing Classes

BoxLang allows you to execute any `*.bx`class as long as it has a method called `main()`by convention. All the arguments passed into the file execution will be collected and passed into the function via the `args`argument.

{% code title="task.bx" %}

```java
class {

    function main( args = [ ] ) {
        println( "Hola from my task! #now()#" );
        println( "The passed args are: " );
        println( args );
    }

}
```

{% endcode %}

The `args`argument is an array and it will contain all the arguments passed to the execution of the class.

```bash
boxlang task.bx hola --many options=test
```

If you execute this function above, the output will be:

```bash
Hola from my task! { ts '2025-02-11 22:15:44' }
The passed args are:
[
  hola,
  --many,
  options=test
]
```

Class executions are a great way to build tasks that have a deterministic approach to execution. We parse the arguments for you, and you can focus on building your task.

## Executing Scripts / Templates

In addition to executing classes, you can execute `*.bxs`scripts that can do your bidding. The difference is that this is a flat source code script that executes from the top down. It can contain functions, scope usage, imports, and create any class.

{% code title="hello.bxs" %}

```groovy
message = "Hola from my task! #now()#";
println( message );
println( "The passed args are: " );
println( CLIGetArgs( ) );
```

{% endcode %}

Then, if we execute it, we can see this output:

```bash
╰─ boxlang hello.bxs hola luis=majano --test

Hola from my task! { ts '2025-02-11 22:29:44' }
The passed args are:
{
  positionals : [
      hola,
    luis=majano
  ],
  options : {
    test : true
  }
}
```

What do you see that's different? We don't have the incoming arguments as an argument since it's a script. However, we can use the `CLIGetArgs()`BIF, and it will give you a structure of two keys:

- `positionals`- An array of positional values passed to the script
- `options`- Name value pairs detected as options

{% hint style="info" %}
You can also get the arguments via the `server.cli.parsed`variable, which already contains this structure.
{% endhint %}

```groovy
message = "Hola from my task! #now()#";
println( message );
println( "The passed args are: " );
println( server.cli.parsed );
```

Here is the output:

```bash
╰─ boxlang hello.bxs hola luis=majano --test

Hola from my task! { ts '2025-02-11 22:29:44' }
The passed args are:
{
  positionals : [
      hola,
    luis=majano
  ],
  options : {
    test : true
  }
}
```

{% hint style="warning" %}
Please note that executing templates is the same as scripts, but your template uses templating language instead, which can be helpful if you produce some markup (HTML, Markdown, etc.)
{% endhint %}

## SheBang Scripts

SheBang scripts are text files containing a sequence of commands for a computer operating system. The term "shebang" refers to the `#!` characters at the beginning of the script, which specify the interpreter that should be used to execute the script. These scripts are commonly used in Unix-like operating systems to automate tasks. You can run scripts directly from the command line using a shebang line without explicitly invoking the interpreter. BoxLang supports these scripts, so the OS sees them as just pure shell scripts, but you are coding in BoxLang scripting.

{% hint style="success" %}
A SheBang script is just basically a `*.bxs`script.
{% endhint %}

{% code title="hola.sh" %}

```bash
#!/usr/bin/env boxlang

println( "Hello World! #now()#" );
println( CLIGetArgs( ) );
```

{% endcode %}

As you can see from the sample above, the first line is what makes it a SheBang script the operating system can use. It passes it to the `boxlang`binary for interpretation. Also, note that you can pass arguments to these scripts like any other script and the `CLIGetArgs()`or the `server.cli.parsed` variables will be there for you to use.

```bash
# Execute the script
./hola.sh

# Execute it with a name argument and a simple option
./hola.sh --name=luis -d
```

## BoxLang CLI Options and Flags

BoxLang provides a comprehensive set of CLI options and flags for various development and execution scenarios. All BoxLang-specific options are prefixed with `--bx-` to avoid conflicts with other tools.

### Global Options

| Option | Description |
|--------|-------------|
| `-h, --help` | Show help message and exit |
| `--version` | Show version information and exit |
| `--bx-debug` | Enable debug mode with timing information |
| `--bx-config <PATH>` | Use custom BoxLang configuration file. When omitted, a `.boxlang.json` in the current working directory is loaded automatically (1.18+) |
| `--bx-home <PATH>` | Set BoxLang runtime home directory |
| `--bx-code <CODE>` | Execute inline BoxLang code directly |
| `--bx-printAST` | Print Abstract Syntax Tree (JSON) for a file, inline code (`--bx-code`), or stdin |
| `--bx-transpile` | Transpile BoxLang code to Java |

### Environment Variables

You can also control BoxLang behavior using environment variables:

| Environment Variable | Description |
|---------------------|-------------|
| `BOXLANG_DEBUG=true` | Enable debug mode |
| `BOXLANG_CONFIG=/path/config.json` | Override configuration file path. Takes precedence over a `.boxlang.json` in the working directory |
| `BOXLANG_HOME=/path/to/home` | Set runtime home directory |
| `BOXLANG_TRANSPILE=true` | Enable transpile mode |
| `BOXLANG_PRINTAST=true` | Enable AST printing |

### Launcher JVM Configuration

_New in 1.20.0._ One convention supplies JVM options and system properties to the `boxlang` launcher and to any module launcher, such as `boxlang-miniserver` or `box`. Sources are applied from least to most specific, and the last one wins because the JVM uses the last occurrence of a repeated option.

| Order | Source | Format |
|-------|--------|--------|
| 1 | `boxlang.options` and `boxlang.properties` in the BoxLang home | `.options`: one JVM argument per line. `.properties`: one `key=value` per line. `#` starts a comment |
| 2 | `<launcher>.options` and `<launcher>.properties` beside the launcher that was invoked | Same as above |
| 3 | `BOXLANG_OPTS` and `BOXLANG_PROPS` | `BOXLANG_OPTS` is a list of JVM arguments. `BOXLANG_PROPS` is `key=value` pairs separated by `;` |
| 4 | `<LAUNCHER>_OPTS` and `<LAUNCHER>_PROPS` | Same as above |

`<LAUNCHER>` comes from the file name of the launcher that was invoked, in upper case: `box` gives `BOX_OPTS`, and `boxlang-miniserver` gives `BOXLANG_MINISERVER_OPTS`. Layer 4 is skipped for the `boxlang` launcher itself, since layer 3 already applied.

```bash
# One-off heap and a system property for this run
BOXLANG_OPTS="-Xmx2g" BOXLANG_PROPS="my.flag=true" boxlang script.bxs

# Only for the MiniServer launcher
BOXLANG_MINISERVER_OPTS="-Xmx4g" boxlang-miniserver
```

Module launchers record their own path in `BOXLANG_PROCESS_PATH`, so BoxLang resolves the right launcher name instead of guessing, and a nested launcher keeps the outermost path. A direct run falls back to the launcher it was started from. On Windows, `.env` files and `--envfile` values reach BoxLang, and arguments pass through exactly as typed.

A launcher created for a module's `boxlang.executable` also has to name the BoxLang runtime, because services, cron jobs and shells that never sourced your profile have no BoxLang on `PATH`. The interpreter is resolved in this order:

1. `BOXLANG_INSTALL_HOME/bin/boxlang`. This is checked both when the launcher is created and every time it runs, so a process that sets `BOXLANG_INSTALL_HOME` overrides the interpreter pinned into the launcher.
2. The installer's own `<install folder>/bin/boxlang`, then whatever `boxlang` resolves to on `PATH`. This is what gets pinned into the launcher.
3. When none of those exist, the launcher carries a bare `boxlang` and depends on the caller's `PATH` exactly as it did before.

The BoxLang quick installer, `bx-module`, and CommandBox when it installs a BoxLang module all follow this same order.

### Module Exit Codes

_New in 1.20.0._ A module's `main()` can return the exit code the CLI process exits with, so modules run from scripts and CI can report success or failure.

```js
function main( args ) {
    return validate( args ) ? 0 : 2
}
```

Returning a number sets the exit code. Returning nothing, or a non-number, exits `0`. An exception still exits `1`. Java modules implement `runMain()` for this, and existing `void main()` modules keep working unchanged.

### `.env` Files

The BoxLang CLI automatically loads environment variables from two `.env` files on every startup, in this order:

| File | Scope | Loaded When |
|------|-------|-------------|
| `~/.box.env` | User-level — applies to every CLI invocation for your account | Always |
| `.env` | Project-level — located in the directory where you run `boxlang` | When present |

Project-level values take precedence over user-level values when the same key appears in both files.

```bash
# ~/.box.env  — personal defaults that follow you everywhere
DB_HOST=localhost
DB_PORT=5432
OPENAI_API_KEY=sk-...
```

```bash
# .env  — project-specific overrides (keep this next to your scripts)
DB_HOST=staging.example.com
APP_ENV=staging
```

All variables loaded from either file are accessible via `getSystemSetting()`:

```js
// Works for both user-level (~/.box.env) and project-level (.env) values
dbHost = getSystemSetting( "DB_HOST", "localhost" )
dbPort = getSystemSetting( "DB_PORT", 5432 )
apiKey = getSystemSetting( "OPENAI_API_KEY" )
```

{% hint style="info" %}
The `.env` format is `KEY=VALUE`, one per line. Lines starting with `#` are comments. Quoting values is optional. These files are loaded as Java system properties, so use `getSystemSetting()` rather than `server.system.environment` to access them portably.
{% endhint %}

{% hint style="warning" %}
Never commit `~/.box.env` or a project `.env` containing real secrets to version control. Add `.env` to your `.gitignore`.
{% endhint %}

### Customizing `boxlang.json` <a href="#customizing-boxlang-json" id="customizing-boxlang-json"></a>

The CLI is configured by a `boxlang.json` file. You do not have to edit the one that ships with BoxLang. Instead you layer small override files that only contain the settings you want to change. This works the same way as the `.env` files above: a project-level file next to the command you run, and a user-level file that follows you everywhere.

#### Where BoxLang looks

BoxLang builds its configuration in layers. Each layer overrides the one before it:

| Order | Source | Scope |
|-------|--------|-------|
| 1 | The defaults that ship inside BoxLang | Always loaded |
| 2 | `~/.boxlang/config/boxlang.json` | **User-level.** Applies to every CLI run for your account. Created for you with the defaults on first run. The location follows `BOXLANG_HOME` or `--bx-home` if you set one: `{home}/config/boxlang.json` |
| 3 | `.boxlang.json` in the directory where you run `boxlang` (1.18+), **or** the file named by `--bx-config` / `BOXLANG_CONFIG` | **Project-level.** Applies to this project only |
| 4 | `BOXLANG_*` environment variables and `boxlang.*` Java system properties | Highest priority. See [Configuration](../configuration.md) |

{% hint style="info" %}
The project file and the explicit file are alternatives, not layers. If you pass `--bx-config` or set `BOXLANG_CONFIG`, BoxLang uses that file and does **not** look for a `.boxlang.json` in the working directory. An explicit file always wins over the convention.
{% endhint %}

#### Per project: `.boxlang.json`

Drop a `.boxlang.json` next to the scripts you run and BoxLang picks it up automatically whenever you run `boxlang` from that directory. It only needs the settings you want to change:

```json
{
    "debugMode": true,
    "datasources": {
        "app": {
            "driver": "mysql",
            "host": "${DB_HOST:localhost}",
            "database": "myapp",
            "username": "${DB_USER}",
            "password": "${DB_PASS}"
        }
    }
}
```

```bash
cd ~/projects/myapp
boxlang report.bxs          # uses ~/projects/myapp/.boxlang.json
```

Commit `.boxlang.json` to version control so the whole team shares the same project settings, and keep secrets out of it with `${env.NAME}` placeholders or [encrypted configuration secrets](../configuration/security.md#encrypted-configuration-secrets-bxsecret).

#### Per user: `~/.boxlang/config/boxlang.json`

Put personal defaults that should apply to every project here, such as your preferred logging level or a local development datasource. The project file is applied after it, so project settings win.

{% hint style="warning" %}
Override files are merged by top-level setting. If your project `.boxlang.json` defines `datasources`, that value is used as a whole for `datasources`, rather than being combined entry by entry with the one in your home file. Repeat anything you still need.
{% endhint %}

#### Pointing at a specific file

Use a different file for a single run, a CI job, or a deployment:

```bash
boxlang --bx-config ./config/ci.json myapp.bxs

# or with an environment variable
BOXLANG_CONFIG=./config/ci.json boxlang myapp.bxs
```

#### How this compares to `.env` files

| | Project-level | User-level |
|---|---------------|-----------|
| **Settings** | `.boxlang.json` in the working directory | `~/.boxlang/config/boxlang.json` |
| **Environment variables** | `.env` in the working directory | `~/.box.env` |
| **Wins when both exist** | Project | |

Use `boxlang.json` for BoxLang runtime settings such as datasources, caches, mappings and logging. Use `.env` for values and secrets that you read in your code with `getSystemSetting()`.

For the complete list of settings, see [Configuration](../configuration.md).

### Examples of CLI Options

```bash
# Execute with debug mode enabled
boxlang --bx-debug myapp.bx

# Use custom configuration file
boxlang --bx-config ./custom.json myapp.bx

# Execute inline code
boxlang --bx-code "println( 'Hello BoxLang!' )"

# Print AST for inline code
boxlang --bx-printAST --bx-code "x = 1 + 2"

# Print AST for a file
boxlang --bx-printAST /path/to/MyClass.bx

# Pipe source code via stdin
echo 'result = 1 + 2' | boxlang --bx-printAST

# Integrate with build tools or editors
cat MyComponent.bx | boxlang --bx-printAST | jq '.body[0]'

# Combined options
boxlang --bx-debug --bx-config ./custom.json myapp.bx
```

## Action Commands

BoxLang includes several powerful action commands for development workflows:

### Compile Command

Pre-compile BoxLang templates to class files for improved performance:

```bash
# Get help for compile command
boxlang compile --help

# Compile source directory to target
boxlang compile --source ./src --target ./compiled
```

### CF Transpile Command

Transpile ColdFusion code to BoxLang syntax:

```bash
# Get help for cftranspile command
boxlang cftranspile --help

# Transpile legacy CF code to BoxLang
boxlang cftranspile --source ./legacy --target ./modern
```

### Formatter Command

Format BoxLang and CFML code, or enforce formatting in CI with check mode:

```bash
# Get help for format command
boxlang format --help

# Format project files in place
boxlang format --input ./

# Lint-style enforcement for CI
boxlang format --check --input ./
```

For full formatter configuration, migration guidance from cfformat, and IDE auto-format setup, see [BoxLang Formatter](../ide-tooling/boxlang-formatter.md).

### Feature Audit Command

Audit your code for BoxLang feature compatibility:

```bash
# Get help for featureaudit command
boxlang featureaudit --help

# Audit code and generate report
boxlang featureaudit --source ./myapp --output report.json
```

## Runtime Mode Detection

BoxLang provides several ways to detect the runtime execution context:

### Server Scope Information

The `server` scope contains detailed information about the runtime environment:

```javascript
// Check if running in CLI mode
if ( server.boxlang.cliMode ) {
    println( "Running in CLI mode" );
}

// Check if running in web (servlet/MiniServer) mode — since 1.14.0
if ( server.boxlang.webMode ) {
    println( "Running in web mode" );
}

// Check if running from JAR
if ( server.boxlang.jarMode ) {
    println( "Running in JAR mode" );
}

// Get runtime home directory
println( "Runtime home: " & server.boxlang.runtimeHome );
```

### CLI-Specific Information

When running in CLI mode, additional CLI-specific information is available:

```javascript
// Access CLI execution details
println( "Execution path: " & server.cli.executionPath );
println( "Command: " & server.cli.command );
println( "Raw args: " & server.cli.args.toString( ) );
println( "Parsed args: " & server.cli.parsed.toString( ) );
```

## Inline Code Execution

You can execute BoxLang code directly from the CLI using the `--bx-code` flag:

```bash
boxlang --bx-code "println( 'Hello from BoxLang!' )"
```

## Scheduler Files

You can run BoxLang scheduler files using the `schedule` action command. The file must be a `.bx` component with scheduler definitions. The scheduler will run continuously until you press `Ctrl+C`.

```bash
boxlang schedule ./schedulers/MainScheduler.bx
```

### Scheduler Report

Run `schedule` with no arguments (1.18+) to print a report of how scheduling is configured in `boxlang.json`, which schedulers are loaded and running with their tasks and live stats, which tasks are persisted in `tasks.json`, and how to run a scheduler file. Add `--json` for the same report as a single JSON document that you can pipe into tools like `jq` or hand to an AI agent. Credentials are stripped from the output.

```bash
boxlang schedule
boxlang schedule --json | jq '.tasks'
```

{% hint style="info" %}
For more on schedulers, see the [Scheduler documentation](../../boxlang-framework/asynchronous-programming/scheduled-tasks.md).
{% endhint %}

## REPL Mode

When no arguments are provided, BoxLang starts in **REPL mode** (Read-Eval-Print-Loop):

- Interactive environment for testing and development
- Type expressions and see results immediately
- Supports multi-line expressions and complex code
- Press `Ctrl+C` to exit REPL mode

```bash
# Start REPL mode
boxlang

# You'll see the REPL prompt
BoxLang> println( "Hello from REPL!" )
Hello from REPL!
BoxLang>
```


## CLI Built-In Functions

BoxLang also gives you several built-in functions for interacting with the CLI:

- `CLIClear( ):void` - Clears the console
- `CLIGetArgs( ):struct` - Return a structure of the parsed incoming arguments
- `CLIRead( [ prompt ] ):any`- Read input from the CLI and return the value
- `CLIExit( [ exitCode=0 ] )`- Do a `System.exit( )`with the passed-in exit code

{% hint style="warning" %}
Please note that you have a wealth of built-in functions and components that you can use to build your scripts.
{% endhint %}

## Parsed Arguments

BoxLang automatically parses incoming arguments into a structured format when using the `CLIGetArgs( )` BIF or by accessing the `server.cli.parsed` variable.

The parsed structure contains:

- `options` - A structure of the options (name-value pairs) used to invoke the script
- `positionals` - An array of the positional arguments used to invoke the script

### CLI Argument Formats

BoxLang supports standard CLI argument formats:

| Format | Description | Example |
|--------|-------------|---------|
| `--option` | Boolean option set to `true` | `--debug` |
| `--option=value` | Option with a value | `--config=myfile.json` |
| `--option="value"` | Option with quoted value | `--message="Hello World"` |
| `--option='value'` | Option with single quoted value | `--message='Hello World'` |
| `-o=value` | Shorthand option with value | `-c=config.json` |
| `-o` | Shorthand boolean option set to `true` | `-v` |
| `--!option` | Negation option set to `false` | `--!verbose` |
| `--no-{option}` | Negation option set to `false` | `--no-debug` |

### Multi-Character Shorthand Options

You can combine multiple single-character options:

```bash
# This creates: a=true, b=true, c=true
boxlang myscript.bxs -abc
```

### Parsing Examples

For the following CLI command:

```bash
boxlang myscript.bxs --debug --!verbose --config=prod.json -o='/path/to/file' -v my/path/template
```

The parsed structure will be:

```json
{
  "options": {
    "debug": true,
    "verbose": false,
    "config": "prod.json",
    "o": "/path/to/file",
    "v": true
  },
  "positionals": [ "my/path/template" ]
}
```

### Accessing Parsed Arguments

```javascript
// In a script file (.bxs)
var cliArgs = CLIGetArgs( );
// or
var cliArgs = server.cli.parsed;

// Check for options
if ( cliArgs.options.debug ) {
    println( "Debug mode enabled" );
}

// Process positional arguments
cliArgs.positionals.each( function( arg ) {
    println( "Processing: " & arg );
} );
```

### Advanced CLI Information

The `server.cli` structure provides comprehensive CLI context:

```javascript
// Full CLI context information
var cliInfo = server.cli;

println( "Execution Path: " & cliInfo.executionPath );
println( "Full Command: " & cliInfo.command );
println( "Raw Arguments: " & cliInfo.args.toString( ) );
println( "Parsed Options: " & cliInfo.parsed.options.toString( ) );
println( "Positional Args: " & cliInfo.parsed.positionals.toString( ) );
```

### Ground Rules for CLI Arguments

- Options are prefixed with `--` (long form) or `-` (short form)
- Shorthand options can be combined (e.g., `-abc` = `-a -b -c`)
- Options can be negated with `--!` or `--no-` prefix
- Values can be assigned with `=` and optionally quoted
- Repeated options will override previous values
- Everything after options are treated as positional arguments

## Reading Input

You can easily read input from users by using our handy `CLIRead( )`bif. You can also pass in a `prompt`as part of the method call.

```groovy
var exit = cliRead( "Do you want to continue? (Y/N)" ).trueFalseFormat( );
if ( exit ) {
  cliExit( );
}
```

## Producing Output

As you navigate all the built-in functions and capabilities of BoxLang, let's learn how to produce output to the system console.

- `printLn( )` - Print with a line break to System out
- `print( )` - Print with no line break to System out
- `writeOutput( ), echo( )` - Writes to the output buffer (Each runtime decides what its buffer is. The CLI is the system output, the Web is the HTML response buffer, etc)
- `writeDump( )`- Takes any incoming output and will serialize to a nice string output representation. This will also do complex objects deeply.

```groovy
println( "Time is #now()#" );
```

I get the output:

```bash
╰─ boxlang test.bxs
Time is { ts '2024-05-22 22:09:56' }
```

Hooray! You have executed your first script using BoxLang. Now let's build a class with a `main( args=[ ] )` convention. This is similar to Java or Groovy.

```java
class {

        function main( args=[ ] ) {

               println( "Task called with " & arguments.toString( ) );

                writedump( args );

        }

}
```

You can now call it with zero or more arguments!

```bash
╰─ boxlang Task.bx
Task called with { ARGS=[ ] }

╰─ boxlang Task.bx boxlang rocks
Task called with { ARGS=[ boxlang, rocks ] }
```

## Piping code <a href="#piping-code-11" id="piping-code-11"></a>

You can also pipe statements into the BoxLang binary for execution as well. This assumes script, not tags.

```bash
echo "2+2" | java -jar boxlang-1.0.0.jar
echo "2+2" | boxlang
```

or

```bash
# on *nix
cat test.cfs | java -jar boxlang-1.0.0.jar
cat test.cfs | boxlang

# on Windows
type test.cfs | java -jar boxlang-1.0.0.jar
type test.cfs | boxlang.bat
```

## Module CLI Apps

BoxLang allows you to build CLI applications as modules, making it easy to package, share, and execute reusable command-line tools. To create a module CLI app, simply add a `main( args )` method to your module's `ModuleConfig.bx` file.

When you want to execute a module as a CLI app, use the following convention:

- `module:{name}` - This will execute the module's `ModuleConfig.main( args )` method, passing any CLI arguments to it.

For example, if you have a module named `mytools`, you can run its CLI entry point like this:

```bash
boxlang module:mytools arg1 --option=value
```

This will invoke the `main( args )` method in `ModuleConfig.bx` of the `mytools` module, with all CLI arguments available in the `args` array.

### Example: ModuleConfig.bx

```java
class {

    function main( args = [ ] ) {
        println( "Module CLI called with args:" );
        writedump( args );
        // Your CLI logic here
    }

}
```

This approach lets you build modular CLI utilities that can be distributed and executed just like standalone scripts or classes. You can leverage all BoxLang features, scopes, and built-in functions inside your module CLI apps.

{% hint style="info" %}
For more on modules and conventions, see the [BoxLang Modules documentation](../../boxlang-framework/modularity/README.md).
{% endhint %}

## Embedding Modules in a CLI App

BoxLang also allows you to **embed modules inside your CLI application** for distribution and local usage. This is different from creating a CLI app that executes a module's `main()` method. Embedding modules means your CLI app can include and use additional BoxLang modules as dependencies, making your CLI tool more powerful and modular.

To embed modules, use the `boxlang_modules` folder convention in your CLI app directory. You can install modules locally into this folder using the `bx-module` command with the `--local` flag:

```bash
bx-module install bx-pdf bx-image --local
```

When your CLI app runs, BoxLang will check the `boxlang_modules` folder first for available modules, then fall back to the OS home modules. This allows you to package all required modules with your CLI app for easy distribution and predictable behavior.

**Example directory structure:**

```
mycliapp/
  myscript.bxs
  boxlang_modules/
    bx-pdf/
    bx-image/
```

Your CLI scripts and classes can then use any embedded modules as if they were installed globally.

{% hint style="info" %}
For more on embedding and using modules, see the [BoxLang Modules documentation](../../boxlang-framework/modularity/README.md).
{% endhint %}

## Additional Resources and Examples

### Modern Development Workflow

BoxLang's CLI capabilities make it ideal for modern development workflows:

```javascript
// example-workflow.bx
class {

    function main( args = [ ] ) {
        var cliArgs = CLIGetArgs( );

        // Environment detection
        var isDev = cliArgs.options.env == "development";
        var isDebug = cliArgs.options.debug ?: false;

        if ( isDebug ) {
            println( "🐛 Debug mode enabled" );
            println( "⚙️  Runtime Info:" );
            println( "   - CLI Mode: " & server.boxlang.cliMode );
            println( "   - JAR Mode: " & server.boxlang.jarMode );
            println( "   - Runtime Home: " & server.boxlang.runtimeHome );
        }

        // Process based on environment
        if ( isDev ) {
            runDevelopmentTasks( );
        } else {
            runProductionTasks( );
        }
    }

    private function runDevelopmentTasks( ) {
        println( "🔨 Running development tasks..." );
        // Development-specific logic
    }

    private function runProductionTasks( ) {
        println( "🚀 Running production tasks..." );
        // Production-specific logic
    }
}
```

Usage:

```bash
# Development mode with debug
boxlang --bx-debug example-workflow.bx --env=development --debug

# Production mode
boxlang example-workflow.bx --env=production
```

### Integration Examples

BoxLang CLI can integrate with various tools and workflows:

```bash
# CI/CD Pipeline Integration
boxlang --bx-code "
    println( 'Starting CI/CD Pipeline...' );
    var result = runTests( );
    if ( !result.success ) {
        cliExit( 1 );
    }
    deployApplication( );
    println( 'Pipeline completed successfully!' );
"

# Database Migrations
boxlang migrate.bx --action=up --env=production

# Code Generation
boxlang generate.bx --type=component --name=UserService

# Environment Setup
boxlang setup.bx --install-deps --configure-db
```

### Performance and Debug Information

When using `--bx-debug`, BoxLang provides detailed performance metrics:

```bash
boxlang --bx-debug myapp.bx
```

This outputs:

- Execution timing information
- Memory usage statistics
- Runtime initialization details
- AST parsing time
- Module loading performance

### Community Resources

- 📚 **Documentation**: [https://boxlang.ortusbooks.com/](https://boxlang.ortusbooks.com/)
- 💬 **Community Forum**: [https://community.ortussolutions.com/c/boxlang/42](https://community.ortussolutions.com/c/boxlang/42)
- 💾 **GitHub Repository**: [https://github.com/ortus-boxlang](https://github.com/ortus-boxlang)
- 🌐 **Official Website**: [https://boxlang.io](https://boxlang.io)
- 🎯 **Examples Repository**: [https://github.com/ortus-boxlang/bx-demos](https://github.com/ortus-boxlang/bx-demos)

## Dad Joke Script

Thanks to our evangelist Raymond Camden, we have a cool dad joke script you can find in our demos: [https://github.com/ortus-boxlang/bx-demos](https://github.com/ortus-boxlang/bx-demos)

```java
class {
    variables.apiURL = "https://icanhazdadjoke.com/";

    /**
     * The first argument is a term to search dad jokes on, if not provided, a random dad joke will be fetched.
     * Example: boxlang DadJoke.bx dad
     * Example: boxlang DadJoke.bx
     */
    function main( args = [ ] ) {
        // Use elvis operator to check if a term was passed, else, use an empty string
        var term = ( args[ 1 ] ?: "" ).trim( );

        if ( !term.isEmpty( ) ) {
            apiURL &= "search?term=" & term.urlEncodedFormat( );
        }

        println( "Getting dad joke for term [#term#], please wait..." );
        bx:http url=apiURL result="result" {
            bx:httpparam type="header" name="Accept" value="application/json";
        }
        var data = JSONDeserialize( result.fileContent );

         // possible none were found, use safe navigation operator
         if ( data?.results?.len( ) == 0 ) {
            println( "No jokes found for term: #term#" );
            return cliExit( );
         }

        // If we searched for a term, we need to get a random joke from the results, otherwise, just .joke
        var joke = term.isEmpty( ) ? data.joke : data.results[ randRange( 1, data.results.len( ) ) ].joke;
        println( joke );
    }

}
```

Now you execute it

```bash
// Random joke
boxlang DadJoke.bx

// Term jokes
boxlang DadJoke.bx ice
```

Let's modify it now so that we can prompt the user for the term using the `CLIRead( )`BIF instead of passing it:

```java
var term = ( CLIRead( "What search term would you like to use? (Leave blank for random joke)" ) ).trim( );
```
