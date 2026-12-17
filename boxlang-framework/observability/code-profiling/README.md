---
description: >-
  Measure what your BoxLang code actually executes and how long it takes with the
  built-in code profiler. Turn it on for tests or troubleshooting, then query counts
  and timings per line and per expression.
icon: gauge-max
---

# Code Profiling

BoxLang ships with a built-in code profiler, added in **BoxLang 1.19**. Because the instrumentation is emitted by the compiler itself, there is no Java agent, external profiler or extra license to install. Turn on one option in `boxlang.json`, run your code, and ask the runtime what ran and how long it took.

The profiler records two things for every executable piece of code:

| Measurement | What it tells you |
| --- | --- |
| **Execution count** | Did this code run, and how many times? |
| **Timing** | How long did this code spend on the stack? |

This works for every file type BoxLang compiles, including `.bx`, `.bxs`, `.bxm`, `.cfc`, `.cfm`, `.cfs` and tag templates. Instrumentation happens at compile time, so the file extension makes no difference.

{% hint style="info" %}
Looking for code coverage in your test suite? TestBox uses this profiler automatically. See [TestBox Code Coverage](testbox-code-coverage.md).
{% endhint %}

## 🧩 How it works

The profiler instruments **spans**, not lines. A span is an atomic executable chunk of source. In an expression such as `foo = bar ? baz : bum`, the assignment, `bar`, `baz` and `bum` can each be their own executable span, while punctuation, whitespace, comments, braces and keywords like `else` are not executable at all.

That gives every point in a file one of three states:

| State | Meaning |
| --- | --- |
| **Covered** | Executable code at that point ran at least once |
| **Missed** | Executable code exists there, but it never ran |
| **Not executable** | There is no executable code there — whitespace, comments, punctuation, `else`, and so on |

Because the compiler decides what is executable, the profiler understands branches, short-circuit `&&` and `||`, Elvis operators, ternaries, closures and lambdas, function bodies, class bodies and all other language constructs. It does not depend on debug line tables, so compiled code is the source of truth.

Instrumentation is baked into compiled classes along with a **blueprint** describing the file's executable spans. A fresh runtime that loads an already-compiled class from the class cache still gets the blueprint and can profile it without recompiling.

## ⚙️ Two switches

Profiling is controlled by two independent switches: one at compile time and one at runtime.

| Switch | When it applies | What it does |
| --- | --- | --- |
| `codeProfilerEnabled` in `boxlang.json` | Compile time | Controls whether the compiler adds instrumentation to compiled classes. Default is `false`. |
| `profiler.setActive( true )` | Runtime | Starts or stops live recording on already instrumented code. |

### 1. Enable compile-time instrumentation

Set `codeProfilerEnabled` to `true` in your `boxlang.json`:

```json
{
    "codeProfilerEnabled": true
}
```

Or set the environment variable:

```bash
BOXLANG_CODEPROFILERENABLED=true
```

When the setting is `false`, the compiler emits no instrumentation at all: no counts, no timings and no profiling overhead.

{% hint style="warning" %}
The compile-time flag only affects classes compiled **while it is on**. Restart the runtime after changing the setting. If your code was previously compiled with profiling off, clear the disk class cache and the in-memory page cache so everything recompiles with instrumentation:

```js
systemCacheClear( "classfiles" ); // Cached class files on disk
systemCacheClear( "page" );       // Compiled classes in memory
```
{% endhint %}

### 2. Start and stop runtime capture

Instrumented bytecode is dormant while capture is inactive. Get the profiler service from the runtime and turn capture on:

```js
runtime  = getBoxRuntime();
profiler = runtime.getCodeProfilerService();

profiler.setActive( true );
// ... run the code you want to measure ...
profiler.setActive( false );
```

Collected data remains available to query after `setActive( false )`. Turn capture back on to keep recording into the same data, or call `reset()` for a clean session.

| Service method | Behavior |
| --- | --- |
| `setActive( true )` | Starts live recording. Instrumented spans bump their count and accumulate time. |
| `setActive( false )` | Stops recording. Already collected counts and timings stay queryable. |
| `isActive()` | Returns `true` while live capture is on. |
| `reset()` | Clears all collected counts, timings and registered blueprints without changing whether capture is active. Already-loaded instrumented classes re-register on their next execution, and files compiled but not yet run can be recompiled or re-registered. |

{% hint style="info" %}
Disabling and re-enabling capture does not count the time spent disabled against your timings. Each thread's stale timing interval is invalidated when capture restarts.
{% endhint %}

## 🚀 Quick start

Create a small class to profile, `ProfilerTarget.bx`:

```js
class {

    function priceOrder( required numeric orderTotal ) {
        if ( orderTotal >= 100 ) {
            return orderTotal * 0.9;
        } else {
            return orderTotal;
        }
    }

}
```

Then run a script that captures one branch and queries the result:

```js
runtime  = getBoxRuntime();
profiler = runtime.getCodeProfilerService();

// Normally you set "codeProfilerEnabled": true in boxlang.json before startup.
if ( !runtime.getConfiguration().codeProfilerEnabled ) {
    runtime.getConfiguration().codeProfilerEnabled = true;
}

// Start a clean capture.
profiler.reset();
profiler.setActive( true );

targetPath = expandPath( "ProfilerTarget.bx" );
pricer     = new ProfilerTarget();

// Only the "big order" branch executes.
println( "Price for $150 order: #pricer.priceOrder( 150 )#" );

profiler.setActive( false );

ifLine   = profiler.lineAt( targetPath, 5 );
elseLine = profiler.lineAt( targetPath, 7 );

println( "line 5 covered: #ifLine.covered()# (count=#ifLine.count()#)" );
println( "line 7 covered: #elseLine.covered()# (count=#elseLine.count()#)" );
```

The output shows the `if` branch covered and the `else` branch missed:

```text
Price for $150 order: 135
line 5 covered: true (count=1)
line 7 covered: false (count=0)
```

Line 5 is the `return orderTotal * 0.9;` inside the `if`. Line 7 is the `return orderTotal;` in the `else`, which never ran. Run it again with an order total below `100` and the two values flip.

{% hint style="info" %}
Toggling `runtime.getConfiguration().codeProfilerEnabled` in memory only changes the flag. Classes that were already compiled without instrumentation do not gain instrumentation. For real projects, set `codeProfilerEnabled` in `boxlang.json` and restart the runtime.
{% endhint %}

## 🔎 Querying profiler data

All lookups take the source file's path. Use an absolute path, usually via `expandPath()`. The service normalizes paths and, for file lookups, also tolerates different casing or slash directions.

Lines are **1-based**. Columns are **0-based**.

### Line queries

```js
// One line: returns null if the line has no executable code or the file isn't tracked
line = profiler.lineAt( targetPath, 5 );

line.covered(); // true if any executable span on the line ran
line.count();   // execution count of the first/outermost span on the line that ran (0 if none)
line.nanos();   // on-the-stack time for the line, in nanoseconds

// Every executable line in the file, keyed by line number in ascending order
lines = profiler.fileLines( targetPath );
for ( lineNumber in lines ) {
    line = lines[ lineNumber ];
    println( "line #lineNumber#: covered=#line.covered()# count=#line.count()# time=#line.nanos()#ns" );
}
```

`fileLines()` returns only lines touched by executable spans. An empty map means the file is not tracked or has no executable code.

### Span queries

A span is the finer-grained unit behind the line results. Query one by position, by id, or list all spans in a file:

```js
// Span containing a line/column point, or null if the point is not executable
span = profiler.spanAt( targetPath, 5, 12 );

// A specific executable span by 0-based id
span = profiler.span( targetPath, 0 );

// All executable spans touching a line, in source order
spans = profiler.spansOnLine( targetPath, 5 );

// Every executable span in the file, in source/blueprint order
allSpans = profiler.fileSpans( targetPath );
```

Each `Span` exposes its location and timing statistics:

| Member | Description |
| --- | --- |
| `id()` | 0-based span id within the file |
| `startLine()`, `startCol()`, `endLine()`, `endCol()` | Source location of the span (lines 1-based, columns 0-based) |
| `stats()` | The span's timing and execution counters |

The `stats()` object provides:

| Member | Description |
| --- | --- |
| `count()` | Number of times the span executed |
| `totalNanos()` | Self time in nanoseconds — time charged directly to this span, excluding called code |
| `inclusiveNanos()` | Inclusive time in nanoseconds — wall time of calls made from this call site, including everything the called code ran |
| `onStackNanos()` | The single timing number surfaced by reports: inclusive time when the span made calls, self time otherwise |
| `lineNestedNanos()` | Portion of inclusive time already counted by an enclosing call on the same line, excluded from line time to avoid double counting |

{% hint style="info" %}
`totalNanos()` and `inclusiveNanos()` are low-level distinctions. In most cases use `onStackNanos()` on a span or `nanos()` on a line.
{% endhint %}

### Timing semantics

Timings are best-effort wall-clock measurements in nanoseconds:

* Leaf spans that make no calls report their own execution time.
* Call-site spans report how long the call was on the stack, including the called function's body and anything it called.
* Line time is the sum of its spans' on-the-stack time, excluding nested calls on the same line whose time is already inside an enclosing call's inclusive time.
* Counters are thread-safe, and timing intervals are tracked per thread.

Timing is useful for spotting hot lines and hot call sites, but it is a lightweight profiler, not a JVM sampling or allocation profiler.

### Diagnostics

For debugging what the profiler sees, `trackedBlueprints()` returns the map of registered blueprint keys, and `dumpSpans( path )` returns a readable dump of every span, its location, count and source text. `dumpSpans( path, source )` lets you supply the source text yourself, which is useful for ad-hoc code.

## 📦 Aggregated coverage data

The service can build coverage structures for every tracked file, keyed by normalized file path. These are native BoxLang structs and arrays, ready to consume or serialize.

```js
// Per-line coverage for every tracked file
lineCoverage = profiler.buildLineCoverage();

// Per-span coverage for every tracked file
spanCoverage = profiler.buildSpanCoverage();

// JSON strings
lineJSON = profiler.buildLineCoverageJSON();
spanJSON = profiler.buildSpanCoverageJSON();

// Write JSON files
profiler.writeLineCoverageJSON( expandPath( "/build/coverage-lines.json" ) );
profiler.writeSpanCoverageJSON( expandPath( "/build/coverage-spans.json" ) );

// SonarQube Generic Coverage XML
xml = profiler.buildSonarQubeXML();
profiler.writeSonarQubeXML( expandPath( "/build/coverage.xml" ) );
```

By default these include real files (`FILE` blueprints). Ad-hoc source units, such as REPL input or dynamically evaluated code (`SOURCE` blueprints), are excluded unless you explicitly request them through the optional `Blueprint.Kind` filter.

### Line coverage shape

Each file entry contains:

```js
{
    filePath           : "/absolute/path/to/File.bx",
    kind               : "FILE",           // FILE or SOURCE
    numExecutableLines : 12,
    numCoveredLines    : 9,
    percCoverage       : 0.75,             // ratio from 0 to 1, not a percentage
    lines              : {
        "5": { covered: true, count: 3, time: 1450000 }   // time is nanoseconds
    }
}
```

### Span coverage shape

Each file entry contains a `spans` array in blueprint order:

```js
{
    filePath : "/absolute/path/to/File.bx",
    kind     : "FILE",
    spans    : [
        {
            id        : 0,
            startLine : 5,
            startCol  : 8,
            endLine   : 5,
            endCol    : 34,
            count     : 3,
            time      : 1450000   // on-the-stack time in nanoseconds
        }
    ]
}
```

`writeLineCoverageJSON( path, pretty, ... )` and `writeSpanCoverageJSON( path, pretty, ... )` accept a boolean `pretty` flag; the shorter overloads pretty-print by default. Each write method returns the content it wrote so you can also embed it in logs or responses.

## 🧪 Using it with TestBox

TestBox has native code coverage support that reads directly from this profiler. If you are already using TestBox, that is the easiest way to get a line-by-line report and coverage statistics from a test run. See [TestBox Code Coverage](testbox-code-coverage.md) for setup and options.

## 💡 Best practices

* **Keep profiling off by default.** Enable `codeProfilerEnabled` for test runs, local troubleshooting or a short-lived diagnostic environment.
* **Restart after changing the compile-time flag.** Existing compiled classes do not gain instrumentation.
* **Clear the class and page caches once** if you switch profiling on for a project that was already compiled.
* **Measure a focused window.** Call `reset()` before the scenario you care about and `setActive( false )` as soon as it finishes.
* **Use absolute paths** from `expandPath()` when querying files.
* **Use line data for coverage and hot lines**, and span data when you need to know which expression or call site is responsible.
