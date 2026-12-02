---
description: Install BoxLang with one command. Java 21 is installed for you when it is missing.
icon: sign-posts-wrench
---

# Installation

Install BoxLang with one command. The installers also install **Java 21** when your machine does not have it, so there is nothing to set up first.

## 🧭 Pick an installer

|  | [Quick Installer](boxlang-quick-installer.md) | [BVM](boxlang-version-manager-bvm.md) | [MatchBox](../running-boxlang/matchbox.md) |
| --- | --- | --- | --- |
| Best for | One BoxLang version: servers, CI, most developers | Several versions side by side, testing, snapshots | No JVM: native binaries, the browser, WASI, AWS Lambda, ESP32 |
| Installs | BoxLang, MiniServer, Java 21 if missing, CommandBox module | The same, plus version management | The MatchBox runtime, with its own version manager |
| Upgrade | `install-boxlang` | `bvm install latest` | `mvm install latest` |
| Switch versions | Reinstall with a version | `bvm use <version>` | `mvm use <version>` |

## 🚀 Install

### Quick Installer

{% tabs %}
{% tab title="Linux / macOS" %}
```bash
curl -fsSL https://install.boxlang.io | bash
```

Run it as a normal user to install into your home folder, or add `sudo` for a system-wide install:

```bash
curl -fsSL https://install.boxlang.io | sudo bash
```
{% endtab %}

{% tab title="Homebrew" %}
```bash
brew tap ortus-boxlang/boxlang
brew install ortus-boxlang/boxlang/boxlang
install-boxlang
```
{% endtab %}

{% tab title="Windows" %}
Run this in PowerShell as an administrator:

```powershell
powershell -NoExit -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://install-windows.boxlang.io'))"
```

The Windows quick installer does not install Java. Install Java 21 first, see [Java](./#java).
{% endtab %}
{% endtabs %}

### BVM

{% tabs %}
{% tab title="Linux / macOS" %}
```bash
curl -fsSL https://install-bvm.boxlang.io | bash
```
{% endtab %}

{% tab title="Homebrew" %}
```bash
brew tap ortus-boxlang/boxlang
brew install ortus-boxlang/boxlang/bvm
bvm install latest && bvm use latest
```
{% endtab %}

{% tab title="Windows" %}
```powershell
iwr -useb https://install-bvm-windows.boxlang.io | iex
```
{% endtab %}
{% endtabs %}

### MatchBox

MatchBox is the Rust runtime. It needs no JVM and installs with its own version manager, `mvm`.

{% tabs %}
{% tab title="Linux / macOS" %}
```bash
curl -fsSL https://raw.githubusercontent.com/ortus-boxlang/matchbox-quick-installer/main/install/install.sh | bash
mvm install latest
mvm use latest
```
{% endtab %}

{% tab title="Windows" %}
Run this in PowerShell:

```powershell
Invoke-WebRequest -Uri https://raw.githubusercontent.com/ortus-boxlang/matchbox-quick-installer/main/install/install.ps1 -OutFile install-mvm.ps1
.\install-mvm.ps1
```

Then run `mvm install latest` and `mvm use latest`.
{% endtab %}
{% endtabs %}

MatchBox complements the JVM runtime and does not replace it, so check [compatibility](../running-boxlang/matchbox.md) for your target.

### ✅ Check it works

Open a new terminal, or load your shell profile as the installer tells you, then run the command for what you installed:

```bash
boxlang --version      # Quick Installer or BVM
matchbox --version     # MatchBox, run mvm doctor if it is not found
```

{% hint style="info" %}
The Quick Installer and BVM show a short menu: **Recommended** (everything, no questions) or **Customize**. Add `--yes` to skip the menu in scripts.
{% endhint %}

## ☕ Java

BoxLang on the JVM needs **Java 21 or newer**. MatchBox needs no Java.

* **Linux and macOS installers** use the Java 21+ you already have. If there is none, they install a Java 21 JRE for you. Pass `--without-jre` to skip that.
* **BVM on Windows** also installs Java 21 when it is missing.
* **Quick Installer on Windows**: install Java 21 first. Run this in an **administrator** PowerShell. It installs a JRE and sets `JAVA_HOME`:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -NoExit -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://downloads.ortussolutions.com/ortussolutions/boxlang-quick-installer/helpers/install-jre.ps1'))"
```

* **By hand**: get the Java 21 JRE for your OS from [Adoptium](https://adoptium.net/temurin/releases/?package=jre\&version=21), or use your package manager:

| OS | Command |
| --- | --- |
| Debian / Ubuntu | `sudo apt-get install openjdk-21-jre` |
| RHEL / Fedora | `sudo yum install java-21-openjdk` |
| Arch | `sudo pacman -S jre21-openjdk` |
| Void | `sudo xbps-install openjdk21` |

{% hint style="warning" %}
The BoxLang/CFML to Java transpiler needs a **JDK**, not just a JRE.
{% endhint %}

## 🧪 Try it: the REPL

Run `boxlang` with no arguments to start the REPL. It remembers state, so you can define variables and use them in later lines.

<figure><img src="../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

## 📦 Downloads for every runtime

The installers cover the OS runtime and the MiniServer. For other runtimes, start here:

| Runtime | Get it |
| --- | --- |
| OS runtime (zip, all OSs) | [boxlang-latest.zip](https://downloads.ortussolutions.com/ortussolutions/boxlang/boxlang-latest.zip) |
| Windows installer | [boxlang-installer.exe](https://downloads.ortussolutions.com/ortussolutions/boxlang/boxlang-installer.exe) |
| MiniServer | [boxlang-miniserver-latest.zip](https://downloads.ortussolutions.com/ortussolutions/boxlang-runtimes/boxlang-miniserver/boxlang-miniserver-latest.zip), [guide](../running-boxlang/miniserver.md) |
| CommandBox | `box install commandbox-boxlang`, [guide](../running-boxlang/commandbox.md) |
| Servlet (WAR or JAR) | [boxlang-servlet-latest.war](https://downloads.ortussolutions.com/ortussolutions/boxlang-runtimes/boxlang-servlet/boxlang-servlet-latest.war), [boxlang-servlet-latest-all.jar](https://downloads.ortussolutions.com/ortussolutions/boxlang-runtimes/boxlang-servlet/boxlang-servlet-latest-all.jar) |
| Spring Boot | [Spring Boot guide](../running-boxlang/spring-boot.md) |
| Docker | [Docker guide](../running-boxlang/docker.md) |
| MatchBox (no JVM) | [MatchBox page](../running-boxlang/matchbox.md), [online playground](https://matchbox.boxlang.io/playground/) |
| AWS Lambda | [runtime jar](https://downloads.ortussolutions.com/ortussolutions/boxlang-runtimes/boxlang-aws-lambda/boxlang-aws-lambda-latest-all.jar), [starter](https://github.com/ortus-boxlang/boxlang-starter-aws-lambda) |
| Google Cloud Functions | [runtime](https://github.com/ortus-boxlang/boxlang-google-functions), [starter](https://github.com/ortus-boxlang/boxlang-starter-google-functions) |
| Azure Functions | [runtime](https://github.com/ortus-boxlang/boxlang-azure-functions), [starter](https://github.com/ortus-boxlang/boxlang-starter-azure-functions) |

## ➡️ Next steps

* **Run something**: [Running BoxLang](../running-boxlang/README.md)
* **Add modules**: [Modules](modules.md). The quick installer includes the `bx-module` command.
* **Set up your editor**: [IDE & Tooling](../ide-tooling/README.md), with extensions for VSCode and IntelliJ.
* **Learn by doing**: [BoxLings](https://github.com/ortus-boxlang/boxlings), our interactive CLI course.
* **More modules**: the BoxLang+ and ++ module list is in the [BoxLang+ section](../../boxlang-framework/boxlang-plus/modules/README.md).
