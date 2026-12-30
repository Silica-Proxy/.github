<p align="center">
  <a href="https://github.com/Silica-Proxy/Silica-Proxy">
    <img src="https://raw.githubusercontent.com/Silica-Proxy/Silica-Proxy/main/logo.png" alt="SilicaProxy" width="320">
  </a>
</p>

<h3 align="center">The open source artifact firewall for npm, PyPI and Maven</h3>

SilicaProxy sits between your artifact repository (Nexus, Artifactory…) and the public registries. It checks every package download and blocks the dangerous ones before they reach your builds:

- **Known vulnerabilities and malware**, from OSV, GHSA, GitLab Advisory and OpenSSF
- **Newly published versions**, quarantined until they reach a minimum age
- **Deprecated or yanked packages**
- **Dependency confusion** on your internal namespaces
- **Your own rules**, kept in a Git repository
- **Typosquatting and malicious behavior**, with the optional scanners below

## Projects

| Project | Role | Docker image |
|---|---|---|
| **[Silica-Proxy](https://github.com/Silica-Proxy/Silica-Proxy)** | The proxy: intercepts downloads and decides to allow or block | [`silicaproxy`](https://hub.docker.com/r/silicaproxy/silicaproxy) |
| **[Silica-Proxy-Interface](https://github.com/Silica-Proxy/Silica-Proxy-Interface)** | Web console: what was blocked, why, and what to do about it | [`silicaproxyinterface`](https://hub.docker.com/r/silicaproxy/silicaproxyinterface) |
| **[Package-Name-Guardian](https://github.com/Silica-Proxy/Package-Name-Guardian)** | Optional scanner: detects names that imitate popular packages (`lodahs` / `lodash`) | [`packagenameguardian`](https://hub.docker.com/r/silicaproxy/packagenameguardian) |
| **[Package-Behavior-Guardian](https://github.com/Silica-Proxy/Package-Behavior-Guardian)** | Optional scanner: static analysis of package contents, to catch compromised releases before an advisory exists | [`packagebehaviorguardian`](https://hub.docker.com/r/silicaproxy/packagebehaviorguardian) |

```mermaid
flowchart LR
    B[Builds and developers] --> R[Artifact repository]
    R --> P[Silica-Proxy]
    P --> U[npm, PyPI, Maven Central]
    P -. validation .-> N[Package-Name-Guardian]
    P -. validation .-> G[Package-Behavior-Guardian]
    C[Silica-Proxy-Interface] --> P
```

## Get started

- [Quickstart](https://github.com/Silica-Proxy/Silica-Proxy#quickstart): run the proxy and its console with Docker Compose
- [Integration](https://github.com/Silica-Proxy/Silica-Proxy/blob/main/docs/integration.md): connect Nexus, Artifactory or another repository manager
- [Observation mode](https://github.com/Silica-Proxy/Silica-Proxy/blob/main/docs/observation-mode.md): see what would be blocked, without blocking anything
- [Advanced setup](https://github.com/Silica-Proxy/Silica-Proxy/blob/main/docs/advanced-setup.md): add the two scanners

## Contributing

Contributions are welcome: see [CONTRIBUTING.md](https://github.com/Silica-Proxy/Silica-Proxy/blob/main/CONTRIBUTING.md). To report a vulnerability, follow [SECURITY.md](https://github.com/Silica-Proxy/Silica-Proxy/blob/main/SECURITY.md).

All projects are released under the Apache License 2.0.
