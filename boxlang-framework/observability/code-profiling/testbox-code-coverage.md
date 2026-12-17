---
description: >-
  Get free code coverage from your TestBox suite using BoxLang's built-in code
  profiler. Enable one runtime setting, add a coverage block to your runner, and
  review line-by-line coverage for BoxLang and CFML files.
icon: shield-check
---

# TestBox Code Coverage

TestBox has built-in code coverage, and on BoxLang it uses the runtime's own [code profiler](README.md) as its coverage engine. There is no Java agent, external profiler or extra license to install.

When you run TestBox on BoxLang and `codeProfilerEnabled` is on, TestBox automatically selects the BoxLang coverage provider. If the profiler is not enabled, TestBox falls back to the FusionReactor provider, as it always has. On BoxLang, coverage is one runtime setting and one runner option away.

Coverage works for all source file types the BoxLang compiler handles: `.bx`, `.bxs`, `.bxm`, `.cfc`, `.cfm`, `.cfs` and templates. Test specs, modules and framework code can be excluded with filters.

## ⚙️ Step 1 — Enable the profiler

Enable compile-time instrumentation in your BoxLang runtime configuration:

```json
{
    "codeProfilerEnabled": true
}
```

Or use the environment variable:

```bash
BOXLANG_CODEPROFILERENABLED=true
```

Common `boxlang.json` locations:

| Runtime | Configuration file |
| --- | --- |
| CLI / MiniServer | `~/.boxlang/config/boxlang.json` |
| CommandBox server | `~/.commandbox/servers/{serverHome}/WEB-INF/boxlang/config/boxlang.json` |

Instrumentation is emitted at compile time, so **restart the runtime** after enabling the flag. If your code was previously compiled with profiling off, clear both caches once so everything recompiles:

```js
systemCacheClear( "classfiles" ); // Cached class files on disk
systemCacheClear( "page" );       // Compiled classes in memory
```

{% hint style="info" %}
BoxLang records only what was compiled with instrumentation. A class compiled while `codeProfilerEnabled` was `false` has no profiler spans, so coverage cannot see it.
{% endhint %}

## 🧾 Step 2 — Enable coverage in TestBox

Coverage is configured through the `coverage` struct in your TestBox `options`. Here is an excerpt from a `tests/runner.bxm`:

```js
testbox = new testbox.system.TestBox(
    directory = {
        mapping = "tests.specs",
        recurse = true
    },
    options = {
        coverage = {
            enabled       = true,
            pathToCapture = expandPath( "/src" ),
            blacklist     = "/tests/**",
            browser       = {
                outputDir = expandPath( "/build/coverage" )
            }
        }
    }
);

writeOutput( testbox.run( reporter = "simple" ) );
```

### Coverage options

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `false` | Turns coverage on. Coverage is always opt-in. |
| `pathToCapture` | `/root` mapping or web root | Root folder of source files to measure. Use an absolute path and point it at application code, not tests. Must be an existing directory when coverage is enabled. |
| `whitelist` | empty | Comma-delimited list (or array) of file globbing patterns relative to `pathToCapture` for files to **include**. When empty, everything under `pathToCapture` is matched. |
| `blacklist` | empty | Comma-delimited list (or array) of file globbing patterns relative to `pathToCapture` for files to **exclude**. |
| `browser.outputDir` | empty | Optional folder for a static HTML code browser with a file tree, coverage percentages and line-by-line highlighting. When set, the folder is wiped and recreated on every run — point it at a temp or build directory. |
| `sonarQube.XMLOutputPath` | empty | Optional absolute file path for a SonarQube Generic Coverage XML report. |
| `coverageTresholds.good` | `85` | Percentage at or above which a file is shown as good in the report. |
| `coverageTresholds.bad` | `50` | Percentage below which a file is shown as bad in the report. |
| `isBatched` | `false` | Enables batched coverage reporting, useful when splitting large test suites across multiple TestBox runs. |

{% hint style="warning" %}
The option name is spelled `coverageTresholds` (with one `h`), matching TestBox's existing API.
{% endhint %}

### URL parameters for the built-in runners

TestBox's HTML and streaming runners expose the same settings as URL parameters:

| URL parameter | Coverage option |
| --- | --- |
| `coverageEnabled` | `enabled` |
| `coveragePathToCapture` | `pathToCapture` |
| `coverageWhitelist` | `whitelist` |
| `coverageBlacklist` | `blacklist` |
| `coverageBrowserOutputDir` | `browser.outputDir` |
| `coverageSonarQubeXMLOutputPath` | `sonarQube.XMLOutputPath` |
| `isBatched` | `isBatched` |

The HTML and streaming runners default `coverageBlacklist` to `/testbox`, keeping the TestBox framework itself out of reported coverage.

## ▶️ Step 3 — Run your tests

Run your suite the same way you always do. No special command is needed.

TestBox manages the profiler lifecycle for you:

1. **When tests begin**, TestBox resets the profiler to start a fresh capture, clears the in-memory page pool and activates live capture. Compiled class files are not wiped; unchanged files reuse the blueprint carried by their compiled class.
2. **While tests run**, the profiler records execution counts and timings for every instrumented span.
3. **When tests end**, TestBox deactivates live capture. The compile-time `codeProfilerEnabled` setting is left as you configured it.
4. **After the run**, TestBox reads per-line counts, builds coverage statistics and writes any configured reports — the HTML code browser, SonarQube XML and the coverage section in the TestBox reporter.

### Files that never ran

Source files under `pathToCapture` that were never executed during the tests are still measured. TestBox compiles them (without running them) so the profiler registers their executable spans, and reports their executable lines as missed instead of leaving them out.

* A file that cannot be compiled is flagged with a compile error in the coverage results.
* A file with no executable code at all — for example, a template containing only comments — is not reported as 0% coverage.

### Reading the report

When coverage is enabled, TestBox adds a coverage summary to its reporter output. Depending on your options you also get:

| Output | What it shows |
| --- | --- |
| **Reporter coverage section** | Overall coverage statistics and, when generated, the location of the HTML report |
| **HTML code browser** (`browser.outputDir`) | File tree with per-file coverage percentages, and line-by-line highlighting for covered and missed code |
| **SonarQube XML** (`sonarQube.XMLOutputPath`) | Generic coverage XML for import into SonarQube or another tool that consumes it |

The HTML browser highlights branches that never ran, loops that were never entered, unused error handling and methods whose bodies never executed.

## 💡 Tips

* **Point `pathToCapture` at app code, not tests.** Use `blacklist` (for example `/tests/**`, `/modules/**`) to keep specs and third-party code out.
* **Remember the restart.** Changing `codeProfilerEnabled` requires recompiling code; restart the runtime and clear caches if your classes were compiled earlier.
* **Treat the browser output folder as disposable.** It is deleted and recreated on each run.
* **Commit the runner config, not the reports.** Generated coverage output belongs in a build or temp directory, not in source control.
* **Use the profiler directly when you need timings.** TestBox coverage reports counts; the same captured data includes per-line and per-span timings through the [profiling service API](README.md#querying-profiler-data).

## 🔗 Related

* [Code Profiling](README.md) — enable the profiler, query spans and lines, and export coverage data directly from your own code
* [Observability](../README.md) — the full set of BoxLang debugging and monitoring tools
