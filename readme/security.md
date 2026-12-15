---
description: How Ortus Solutions finds, prevents, and fixes vulnerabilities across the BoxLang platform and its software supply chain
icon: shield-check
---

# Vulnerability Management & Security Practices

At Ortus Solutions, security is part of the BoxLang software development lifecycle (SDLC). We apply several layers of automated controls to find, assess, and fix vulnerabilities in the platform and its software supply chain.

## 🔍 Vulnerability Detection & Prevention

| Practice | What it does |
| --- | --- |
| **Static analysis (SAST)** | GitHub CodeQL analyzes the BoxLang source for insecure coding patterns and common weaknesses (CWEs). |
| **Software composition analysis (SCA)** | Anchore and Grype scan BoxLang runtime artifacts and their third-party dependencies for known CVEs. |
| **Automated vulnerability scanning** | A weekly scan runs against the stable release branch, and on-demand scans can target the stable or development branch. The workflow can fail the build when findings meet a chosen severity, which defaults to high or critical. |
| **Dependency updates** | GitHub Dependabot monitors and updates Java libraries and CI/CD actions. |
| **Pull request dependency review** | Pull requests are reviewed for newly introduced vulnerable dependencies before they merge. |
| **Secret scanning** | GitGuardian detects exposed credentials, API keys, and tokens, to keep secrets out of our repositories. |
| **Centralized monitoring** | Scan results are uploaded in SARIF format to GitHub Security for central visibility and tracking. |

## 📦 Software Supply Chain Security

* **Software Bill of Materials (SBOM):** Every BoxLang core release since **1.19.0** includes a [CycloneDX](https://cyclonedx.org/) SBOM, so you can audit runtime dependencies independently. See [Software Bill of Materials](../getting-started/configuration/security.md#software-bill-of-materials-sbom) for download locations and how to scan it.
* **Artifact integrity:** SHA-256 checksums are published for distributed artifacts and SBOMs, so you can verify what you download.
* **Secure development lifecycle:** Changes go through pull request reviews, automated and regression testing, continuous integration, and structured issue tracking. See the [Contributing Guide](contributing-guide.md).
* **Open-source transparency:** BoxLang is open source. Anyone can review the source, dependency updates, and vulnerability fixes.

## 🛡️ Runtime & Deployment Security

* **Precompiled deployments:** Compile applications ahead of time into JVM bytecode and deploy them without the original BoxLang source. See the [BoxLang Compiler](../getting-started/ide-tooling/boxlang-compiler.md).
* **Compiler-free production:** The compiler is pluggable. With the `noop` compiler, the runtime loads only precompiled classes and cannot compile BoxLang code dynamically. This reduces the attack surface from unauthorized code compilation.
* **Configurable runtime security:** Restrict Java class imports, built-in functions, components, file operations, and access to sensitive system information. See [Security Configuration](../getting-started/configuration/security.md).
* **Modular architecture:** Deploy only the modules your applications need, which reduces dependencies and attack surface. See [Modules](../getting-started/configuration/modules.md).

## 🚨 Vulnerability Response & Long-Term Maintenance

* **Responsible disclosure:** We maintain a published [security policy](https://github.com/ortus-boxlang/BoxLang/security/policy) and a confidential reporting channel at [security@ortussolutions.com](mailto:security@ortussolutions.com).
* **Patching and remediation:** We investigate and prioritize reported and detected vulnerabilities by severity, impact, and applicability to the BoxLang runtime.
* **Long-Term Support (LTS):** Commercial support offerings provide long-term maintenance, security patches, and direct access to our engineering team, according to your subscription and the supported release lifecycle.

{% hint style="danger" %}
**Found a vulnerability?** Do not open a public issue. Email [security@ortussolutions.com](mailto:security@ortussolutions.com) so we can address it confidentially.
{% endhint %}

Together, these practices give Ortus Solutions a proactive, transparent, layered approach to vulnerability management, covering source code, third-party dependencies, software artifacts, production deployments, and runtime execution.

## 📚 Additional Resources

| Resource | Link |
| --- | --- |
| Source code | [github.com/ortus-boxlang/BoxLang](https://github.com/ortus-boxlang/BoxLang) |
| Security portal | [GitHub Security](https://github.com/ortus-boxlang/BoxLang/security) |
| Security policy | [Security policy](https://github.com/ortus-boxlang/BoxLang/security/policy) |
| Automated security scanning | [security-scans workflow](https://github.com/ortus-boxlang/BoxLang/actions/workflows/security-scans.yml) |
| Release SBOMs and checksums | [Software Bill of Materials](../getting-started/configuration/security.md#software-bill-of-materials-sbom) |
| Release history | [GitHub releases](https://github.com/ortus-boxlang/BoxLang/releases) |
| Security contact | [security@ortussolutions.com](mailto:security@ortussolutions.com) |
