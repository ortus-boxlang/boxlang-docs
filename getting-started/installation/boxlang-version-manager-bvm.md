---
description: Install and switch between several BoxLang versions with one command.
icon: list-tree
---

# BoxLang Version Manager (BVM)

BVM installs several BoxLang versions side by side and switches between them with one command, like `nvm` or `jenv`. Everything lives in your home folder, so you never need `sudo` for BoxLang itself.

<figure><img src="../../.gitbook/assets/bvm.gif" alt="Installing BVM, then installing and switching to the BoxLang snapshot"><figcaption><p>Install BVM, then install and switch to the snapshot build.</p></figcaption></figure>

## 🆚 BVM or the Quick Installer?

| Choose | When |
| --- | --- |
| **BVM** | You test against several BoxLang versions, try snapshots, or work on projects that need different versions. |
| **[Quick Installer](boxlang-quick-installer.md)** | You want one BoxLang version, for example on a server or in CI. |

Both install the same runtime, MiniServer and tools (`boxlang`, `bx`, `boxlang-miniserver`, `bx-module`). BVM adds version management on top.

## 🚀 Install

{% tabs %}
{% tab title="Linux / macOS" %}
```bash
curl -fsSL https://install-bvm.boxlang.io | bash
```

`sh` works too: `curl -fsSL https://install-bvm.boxlang.io | sh`
{% endtab %}

{% tab title="Homebrew" %}
```bash
brew tap ortus-boxlang/boxlang
brew install ortus-boxlang/boxlang/bvm
bvm install latest && bvm use latest
```
{% endtab %}

{% tab title="Windows" %}
Run this in PowerShell:

```powershell
iwr -useb https://install-bvm-windows.boxlang.io | iex
```
{% endtab %}
{% endtabs %}

The installer asks one question: **Recommended** installs BVM, your shell setup, Java 21 if you have none, and the latest BoxLang, with no more prompts. **Customize** lets you pick each part.

<figure><img src="../../.gitbook/assets/bvm-menu.png" alt="The BVM setup menu with Recommended selected"><figcaption><p>The setup menu. Press Enter for Recommended.</p></figcaption></figure>

For scripts and CI, add `--yes`:

```bash
curl -fsSL https://install-bvm.boxlang.io | bash -s -- --yes
```

When it finishes, open a new terminal or run the `source ...` line it prints, then check:

```bash
bvm list
boxlang --version
```

## 💻 Everyday use

```bash
bvm install latest        # the latest stable release
bvm install snapshot      # the latest development build
bvm install 1.2.0         # an exact version
bvm use 1.2.0             # switch to it
bvm list                  # what is installed, the active one is marked
bvm current               # the active version
bvm remove 1.1.0          # delete a version
```

The first version you install is activated for you. Switching only changes which version `boxlang`, `bx` and `boxlang-miniserver` run. Your `~/.boxlang` home, with its config and modules, is shared by all versions.

### Per-project versions

Pin a version for a project with a `.bvmrc` file:

```bash
cd my-project
bvm local 1.2.0     # writes .bvmrc
bvm use             # later: switch to the version in .bvmrc
```

### Commands

| Command | Alias | What it does |
| --- | --- | --- |
| `bvm install <version>` | | Install `latest`, `snapshot` or an exact version. Add `--force` to reinstall. |
| `bvm use [version]` | | Switch version. With no version it reads `.bvmrc`. |
| `bvm local [version]` | | Write, or show, `.bvmrc` for the current folder. |
| `bvm list` | `ls` | Installed versions. |
| `bvm list-remote` | `ls-remote` | Versions you can download. |
| `bvm current` / `bvm which` | | The active version, or its path. |
| `bvm remove <version>` | `rm` | Delete a version. |
| `bvm exec <args>` | `run` | Run the active BoxLang with arguments. |
| `bvm miniserver <args>` | | Start the MiniServer, for example `--port 8080`. |
| `bvm doctor` | `health` | Check your BVM install. |
| `bvm clean` | | Delete cached downloads. |
| `bvm stats` | | Usage and cache statistics. |
| `bvm check-update` | | Check for a new BVM and offer to upgrade it. |
| `bvm uninstall` | | Remove BVM and every BoxLang version it installed. |

{% hint style="info" %}
`snapshot` and `latest` are stored under their real version number, for example `1.3.0-snapshot`. `bvm list` shows the real numbers, and `bvm use snapshot` downloads a fresh build each time. Downloads are checked against SHA-256 checksums for BoxLang 1.3.0 and later.
{% endhint %}

## 🎛️ Installer options

| Option | What it does |
| --- | --- |
| `--yes`, `-y`, `--non-interactive` | No prompts. Installs the recommended set. |
| `--with-java` / `--without-java` | Install Java 21 when missing (the default) or skip it. `--with-jre` and `--without-jre` also work. |
| `--with-shell` / `--without-shell` | Set up your shell profile and `PATH` (the default) or leave them alone. |
| `--with-runtime <version>` / `--without-runtime` | Install `latest`, `snapshot` or an exact version, or no BoxLang at all. |
| `--bvm-home <path>` | Install BVM somewhere other than `~/.bvm`. |
| `--force` | Reinstall over an existing BVM. |
| `--verbose` | Show the full output of every step. |

Any explicit `--with-*` or `--without-*` option also turns off the prompts. To pass options through the one-liner use `bash -s --`:

```bash
curl -fsSL https://install-bvm.boxlang.io | bash -s -- --with-runtime snapshot
```

## 🐚 Shell setup

On Linux and macOS the installer adds one block to your shell profile. It loads `~/.bvm/scripts/bvm-init.sh` (or `bvm-init.fish` for fish), which:

* sets `BVM_HOME` (default `~/.bvm`) and `BOXLANG_HOME` (default `~/.boxlang`)
* puts the BVM commands, the active BoxLang and `~/.boxlang/bin` on your `PATH`
* adds completions for `bvm` and the installed versions in Bash and Zsh

Running the installer again never adds a second block.

| Path | Contents |
| --- | --- |
| `~/.bvm/versions/` | Every installed BoxLang version |
| `~/.bvm/current` | Link to the active version |
| `~/.bvm/bin/` | The commands, which always run the active version |
| `~/.bvm/config` | BVM settings |

{% hint style="info" %}
Java 21 that BVM installs lives in `/usr/local/java` when you are root or can use `sudo`, and in `~/.local/java` otherwise. If you already had Java 21 it is used as is.
{% endhint %}

## 🩺 Troubleshooting

| Problem | Fix |
| --- | --- |
| `bvm: command not found` | Open a new terminal, or run the `source ...` line the installer printed. |
| Something looks broken | `bvm doctor` checks the install. `bvm install <version> --force` reinstalls a version. |
| I want to see what the installer does | Add `--verbose`. |
| Free some disk space | `bvm clean` removes cached downloads. `bvm remove <version>` removes a version. |
