<div align="center">
  <a href="https://www.bhaaratxa.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img alt="Rohit Sharma — GrooveXlabs Principal Security Architect" src="./assets/hero-dark.svg" width="100%" />
    </picture>
  </a>

  <br /><br />

  <a href="https://www.bhaaratxa.com/">
    <img src="https://img.shields.io/badge/BhaaratXa-www.bhaaratxa.com-10B981?style=flat-square&labelColor=111114" alt="BhaaratXa Platform" />
  </a>
  <a href="https://github.com/GrooveXlabs/karo">
    <img src="https://img.shields.io/badge/Karo-v0.2.0_Apache--2.0-10B981?style=flat-square&labelColor=111114" alt="Karo v0.2.0" />
  </a>
  <a href="https://www.bhaaratxa.com/workforce/">
    <img src="https://img.shields.io/badge/Workforce_Studio-v0.3.2_Apache--2.0-18181B?style=flat-square&labelColor=111114" alt="Bhaaratxa Workforce Studio v0.3.2" />
  </a>
  <a href="https://github.com/GrooveXlabs/mission-hud">
    <img src="https://img.shields.io/badge/Mission_HUD-v0.2.0_Apache--2.0-18181B?style=flat-square&labelColor=111114" alt="Mission HUD v0.2.0" />
  </a>
  <a href="https://www.bhaaratxa.com/security/">
    <img src="https://img.shields.io/badge/Security-RFC_9116_%C2%B7_Strict_CSP-18181B?style=flat-square&labelColor=111114" alt="Security Posture" />
  </a>
  <a href="mailto:admin@bhaaratxa.com">
    <img src="https://img.shields.io/badge/Advisory-admin%40bhaaratxa.com-18181B?style=flat-square&labelColor=111114" alt="Contact" />
  </a>
</div>

---

### Executive Overview

Principal Security Architect and founder building **[BhaaratXa Technologies](https://www.bhaaratxa.com/)** — combining 4+ years of production cloud and enterprise systems engineering with enterprise Vulnerability Assessment and Penetration Testing (**Deloitte VAPT alumni**).

Engineering under **GrooveXlabs** focuses on local-first AI developer runtimes, securing the Model Context Protocol (**MCP**) perimeter, deterministic execution verification, and closing the red-to-purple-to-blue defense loop.

---

### Flagship Open-Source Releases (`Apache-2.0`)

| Project | Release & CI | Core Architecture | Links |
|---|---|---|---|
| **[karo](https://github.com/GrooveXlabs/karo)** | [![CI](https://github.com/GrooveXlabs/karo/actions/workflows/ci.yml/badge.svg)](https://github.com/GrooveXlabs/karo/actions/workflows/ci.yml) ![Apache-2.0](https://img.shields.io/badge/Apache--2.0-v0.2.0-10B981?style=flat-square&labelColor=111114) | Scope-locked AppSec workbench & deterministic patch-verification engine (`CLI + Electron Desktop`): 5x `exploit_fails` + `negative_control` + detached-worktree `revert_confirm`, 10-class HTTP/GraphQL bypass sweeps, bounded `cache-probe`, 16-provider `secretRef`-isolated secret validation, two-way SARIF 2.1.0, Ed25519 + NIST FIPS 204 `ML-DSA-65` bundles, `175/175` passing tests, and 15/15 StrykerJS mutation modules `>= 80%`. | [Repository](https://github.com/GrooveXlabs/karo) · [Architecture](https://github.com/GrooveXlabs/karo/blob/main/ARCHITECTURE.md) |
| **[bhaaratxa-workforce](https://github.com/GrooveXlabs/bhaaratxa-workforce)** | [![CI](https://github.com/GrooveXlabs/bhaaratxa-workforce/actions/workflows/ci.yml/badge.svg)](https://github.com/GrooveXlabs/bhaaratxa-workforce/actions/workflows/ci.yml) ![Apache-2.0](https://img.shields.io/badge/Apache--2.0-v0.3.2-10B981?style=flat-square&labelColor=111114) | Multi-agent engineering studio & `bw` CLI orchestrating isolated `bw/<taskId>-<role>` Git worktrees, Windows `CurrentUser` DPAPI key custody, keyed HMAC-SHA256 `.bhaaratxa/audit/exec.jsonl`, SLSA build provenance, and 80 verified checks. | [Release v0.3.2](https://github.com/GrooveXlabs/bhaaratxa-workforce/releases/tag/v0.3.2) · [Docs](https://www.bhaaratxa.com/workforce/docs/) |
| **[mission-hud](https://github.com/GrooveXlabs/mission-hud)** | [![CI](https://github.com/GrooveXlabs/mission-hud/actions/workflows/ci.yml/badge.svg)](https://github.com/GrooveXlabs/mission-hud/actions/workflows/ci.yml) ![Apache-2.0](https://img.shields.io/badge/Apache--2.0-v0.2.0-10B981?style=flat-square&labelColor=111114) | Always-on-top Electron companion HUD & Stdio MCP bridge featuring a `<iframe sandbox="allow-scripts">` (`connect-src 'none'`) Canvas, interactive `xstate` v5 + `@xyflow/react` workflow simulator, `timingSafeEqual` loopback auth, and `shell:false` SHA-256 `GateReceipt` verification. | [Architecture](https://github.com/GrooveXlabs/mission-hud/blob/main/ARCHITECTURE_MAP.md) · [Tag v0.2.0](https://github.com/GrooveXlabs/mission-hud/releases/tag/v0.2.0) |

---

### Ecosystem Architecture

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg" />
    <img alt="GrooveXlabs Defense-in-Depth Security Topology" src="./assets/architecture-dark.svg" width="100%" />
  </picture>
</div>

---

### Open-Source Security & Infrastructure Stack

#### 1. Zero-Trust MCP Security Suite
| Repository | Role | Core Capabilities | License |
|---|---|---|---|
| **[groovewall](https://github.com/GrooveXlabs/groovewall)** | Runtime Firewall | Zero-trust proxy enforcing tool-call boundaries & policy gates for MCP servers | `MIT` |
| **[grooveguard](https://github.com/GrooveXlabs/grooveguard)** | Static Analyzer | Audits MCP manifests & codebases for SSRF, secret exposure, and CVE risks | `MIT` |
| **[groovehub](https://github.com/GrooveXlabs/groovehub)** | Trust Registry | FastAPI registry auto-scoring MCP servers with GrooveGuard + MITRE / Sigma output | `Open Source` |
| **[honeyclaw](https://github.com/GrooveXlabs/honeyclaw)** | Deception Canary | Traps and fingerprints unauthorized MCP clients and automated AI scrapers | `MIT` |

#### 2. Adversarial, Blue/Purple Team & Incident Engineering
| Repository | Domain | Engineering Scope | License |
|---|---|---|---|
| **[groovestrike](https://github.com/GrooveXlabs/groovestrike)** | Penetration Testing | Autonomous MCP-native pentest loop from finding discovery to verified defense | `Open Source` |
| **[redtrack](https://github.com/GrooveXlabs/redtrack)** | Red Team Recon | Fast port enumeration, service fingerprinting, and MITRE ATT&CK attack-path mapping | `MIT` |
| **[purpleforge](https://github.com/GrooveXlabs/purpleforge)** | Detection Engineering | Bridges offensive findings into Sigma detections, Atomic Red Team tests & gap reports | `MIT` |
| **[threathound](https://github.com/GrooveXlabs/threathound)** | Blue Team SOC | Windows event log hunting, IOC extraction, anomaly detection, and Sigma synthesis | `MIT` |
| **[certin-sentinel](https://github.com/GrooveXlabs/certin-sentinel)** | Incident Compliance | Triage, MITRE ATT&CK classification & 6-hour CERT-In / DPDP reporting workflow | `MIT` |
| **[forenchain](https://github.com/GrooveXlabs/forenchain)** | Digital Forensics | Cryptographic forensic evidence chain-of-custody ledger with integrity verification | `Open Source` |

#### 3. Resilient Runtime & AI Tooling Utilities
| Repository | Focus | Technical Summary |
|---|---|---|
| **[groovelink](https://github.com/GrooveXlabs/groovelink)** | API Resilience | Circuit-breaker, exponential retry, rate-limiting & health-check client library |
| **[groovefetch](https://github.com/GrooveXlabs/groovefetch)** | Structured Ingestion | Adaptive Playwright extraction pipeline with strict schema validation for RAG |
| **[toolsmith-agent](https://github.com/GrooveXlabs/toolsmith-agent)** | Tool Research | Autonomous architecture evaluation with multi-gate verification workflow |
| **[bhaaratclaw](https://github.com/GrooveXlabs/bhaaratclaw)** | Local CLI Engine | Local-first Python autonomous CLI assistant & workflow runner |
| **[security-notes](https://github.com/GrooveXlabs/security-notes)** | AppSec Reference | Concise architecture notes across networking, Linux internals, cryptography & VAPT |

---

### Production Platform & Engineering Research (`bhaaratxa.com`)

- **[BhaaratXa Platform (`www.bhaaratxa.com`)](https://www.bhaaratxa.com/)** — Hardened 16-route build-time prerendered Cloudflare Pages platform enforcing strict `'self'` CSP, `X-Frame-Options: DENY`, `Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Resource-Policy: same-origin`, HSTS (`max-age=31536000; includeSubDomains; preload`), and RFC 9116 [`/.well-known/security.txt`](https://www.bhaaratxa.com/.well-known/security.txt).
- **[Engineering Research (`/insights/`)](https://www.bhaaratxa.com/insights/)** — Applied architecture monographs covering isolated Git worktrees + DPAPI key custody, zero-markup BYOK & SSRF-pinned MCP gateways, and OpenAI Python SDK structured output containment.
- **[Advisory & Consulting (`/consulting/`)](https://www.bhaaratxa.com/consulting/)** — Custom enterprise systems, zero-trust VAPT remediation engineering, and deterministic AI workflow architecture.

---

### Core Engineering Stack & Security Standards

- **Application & Runtime:** `TypeScript`, `Python`, `Electron`, `React`, `XState`, `FastAPI`, `Playwright`, `Node.js`
- **Cloud & Security:** `AWS (IAM, VPC, WAF, CloudWatch)`, `Cloudflare Pages`, `OWASP Top 10`, `CVSS v3.1`, `MITRE ATT&CK`, `Sigma`, `Atomic Red Team`, `SARIF 2.1.0`, `ML-DSA-65`
- **Core Invariants:** Zero-trust input boundaries (`Zod` / schema-strict), OS credential custody (`DPAPI` / `safeStorage`), SSRF host pinning, `shell:false` subprocess containment, and immutable hash-chained audit trails.

---

<div align="center">
  <sub>
    <strong>Rohit Sharma</strong> · Principal Security Architect &amp; Founder, <a href="https://www.bhaaratxa.com/">BhaaratXa Technologies</a> ·
    <a href="mailto:admin@bhaaratxa.com">admin@bhaaratxa.com</a> ·
    <a href="https://www.bhaaratxa.com/.well-known/security.txt">security.txt</a>
  </sub>
</div>
