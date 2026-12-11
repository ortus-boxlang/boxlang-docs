---
description: Install, upgrade and remove one BoxLang version with a single command.
icon: bolt
---

# BoxLang Quick Installer

The quick installer puts one BoxLang version on your machine: the runtime, the MiniServer, the `bx-module` module manager and, if you have no Java 21, a Java 21 JRE. Need several versions side by side? Use [BVM](boxlang-version-manager-bvm.md).

<figure><img src="../../.gitbook/assets/quick-installer.gif" alt="Installing BoxLang with the quick installer on Linux"><figcaption><p>Installing on a machine with no Java: pick Recommended, then check the version.</p></figcaption></figure>

## 🚀 Install

{% tabs %}
{% tab title="Linux / macOS" %}
```bash
curl -fsSL https://install.boxlang.io | bash
```

For a system-wide install add `sudo`:

```bash
curl -fsSL https://install.boxlang.io | sudo bash
```

`sh` works too: `curl -fsSL https://install.boxlang.io | sh`
{% endtab %}

{% tab title="Homebrew" %}
```bash
brew tap ortus-boxlang/boxlang
brew install ortus-boxlang/boxlang/boxlang
install-boxlang
```
{% endtab %}

{% tab title="Windows" %}
Run this in PowerShell as an administrator. Install [Java 21](./#java) first, the Windows installer does not do it for you.

```powershell
powershell -NoExit -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://install-windows.boxlang.io'))"
```
{% endtab %}
{% endtabs %}

The installer asks one question: **Recommended** installs everything with no more prompts, **Customize** lets you choose the version and what to install.

<figure><img src="../../.gitbook/assets/quick-installer-menu.png" alt="The quick installer setup menu with Recommended selected"><figcaption><p>The setup menu. Press Enter for Recommended.</p></figcaption></figure>

In scripts and CI skip the question with `--yes`:

```bash
curl -fsSL https://install.boxlang.io | bash -s -- --yes
```

When it finishes, open a new terminal or load your shell profile (the installer prints the exact file), then run:

```bash
boxlang --version
```

## 📂 What you get

| | Run as a normal user | Run with `sudo`, or as root |
| --- | --- | --- |
| BoxLang | `~/.local/boxlang` | `/usr/local/boxlang` |
| Commands | `~/.local/bin` | `/usr/local/bin` |
| Your BoxLang home | `~/.boxlang` | `~/.boxlang` |

Java 21 is only installed when you have none. It goes to `/usr/local/java/openjdk-21-jre` (linked to `/usr/local/bin/java`) when you are root or can use `sudo`, even if you did not type it. Otherwise it goes to `~/.local/java/openjdk-21-jre`.

Commands installed:

| Command | Purpose |
| --- | --- |
| `boxlang`, `bx` | The BoxLang runtime and [REPL](../running-boxlang/README.md) |
| `boxlang-miniserver`, `bx-miniserver` | The [MiniServer](../running-boxlang/miniserver.md) |
| `box` | [CommandBox](https://commandbox.ortusbooks.com/), installed as the `bx-cli` module |
| `bx-module` | Install and manage [modules](modules.md) |
| `install-boxlang` | This installer, for upgrades and removal |

The launchers that wrap a module — `box` included — record their own path in `BOXLANG_PROCESS_PATH` unless it is already set, so a program that starts one of them again (a service, for example) can reuse the same launcher. They also resolve the BoxLang interpreter from `BOXLANG_INSTALL_HOME` first, both when they are created and when they run.

{% hint style="info" %}
No administrator needed. An account without `sudo` rights gets BoxLang and Java in its home folder.
{% endhint %}

## ⚙️ Environment

On Linux and macOS the installer writes one small script, `<install folder>/scripts/boxlang-init.sh`, and adds a single line to your shell profile that loads it. It sets:

| Variable | Value |
| --- | --- |
| `BOXLANG_INSTALL_HOME` | The install folder, for example `/usr/local/boxlang` |
| `BOXLANG_HOME` | `~/.boxlang`, unless you already set it |
| `JAVA_HOME` | The Java the installer installed. Not set when you already had Java. |
| `PATH` | The BoxLang commands, your `~/.boxlang/bin` and that Java |

The script also loads the shell completions. Running the installer again rewrites it and never adds a second line to your profile. Another user on a system-wide install gets the commands automatically. To get the variables too, they add this to their profile:

```bash
. /usr/local/boxlang/scripts/boxlang-init.sh
```

{% hint style="info" %}
On Windows the installer adds BoxLang to your user `PATH` and sets `BOXLANG_HOME` to `<install folder>\home` (default `C:\boxlang\home`).
{% endhint %}

## 🔄 Upgrade, versions and uninstall

```bash
# Upgrade to the latest stable release
install-boxlang

# A specific version, or the latest snapshot
install-boxlang 1.2.0
install-boxlang snapshot

# Is there a newer version?
install-boxlang --check-update

# Remove BoxLang. Java is removed too, only if the installer installed it
install-boxlang --uninstall

# Remove BoxLang but keep that Java
install-boxlang --uninstall --keep-java
```

Uninstall never touches a Java that was already on your machine, and it keeps your `~/.boxlang` folder.

## 🎛️ Options

| Option | What it does |
| --- | --- |
| `--yes`, `-y` | No prompts. Installs the recommended set. |
| `--non-interactive` | Never ask. Upgrades an existing install automatically. |
| `--system` | Install system-wide. Needs `sudo`. |
| `--force` | Reinstall even if it is already installed. |
| `--with-jre` / `--without-jre` | Install Java 21 when missing (the default) or skip it. |
| `--with-commandbox` / `--without-commandbox` | Include the CommandBox module (the default) or skip it. |
| `--keep-existing` | Exit cleanly if BoxLang is already installed. |
| `--verbose` | Show the full output of every step. |
| `--boxlang-path`, `--miniserver-path`, `--installer-scripts-path` | Install from local files instead of downloading. For offline machines. |
| `--help`, `-h` | List everything. |

## 🧩 Modules

`bx-module` installs modules from [ForgeBox](https://forgebox.io/type/boxlang-modules):

```bash
bx-module install bx-compat-cfml
bx-module list
bx-module update
```

Everything else, including `--local` installs for one project, is in the [Modules guide](modules.md).

## 🩺 Troubleshooting

| Problem | Fix |
| --- | --- |
| `boxlang: command not found` | Open a new terminal, or run the `source ...` line the installer printed. |
| `JAVA_HOME is not set` | Same as above. The profile line sets it. |
| It asks for a `sudo` password | Only the system-wide Java install needs it. If your account cannot use `sudo`, Java goes in your home folder instead. |
| No internet on the target machine | Download the zips and use `--boxlang-path`, `--miniserver-path` and `--installer-scripts-path`. |
| I want to see what it is doing | Add `--verbose`. |
