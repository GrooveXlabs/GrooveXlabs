<div align="center">
  <a href="https://www.bhaaratxa.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img alt="Rohit Sharma - BhaaratXa Engineering & GrooveXlabs Open Source" src="./assets/hero-dark.svg" width="100%" />
    </picture>
  </a>

  <br /><br />

  <a href="https://www.bhaaratxa.com/">
    <img src="https://img.shields.io/badge/BhaaratXa-www.bhaaratxa.com-10B981?style=flat-square&labelColor=111114" alt="BhaaratXa Engineering" />
  </a>
  <a href="https://github.com/GrooveXlabs/bhaaratxa-workforce">
    <img src="https://img.shields.io/badge/Workforce_Studio-v0.3.2_Apache--2.0-10B981?style=flat-square&labelColor=111114" alt="BhaaratXa Workforce Studio v0.3.2 Apache-2.0" />
  </a>
  <a href="https://github.com/GrooveXlabs/karo">
    <img src="https://img.shields.io/badge/Karo-v0.2.0_Apache--2.0-10B981?style=flat-square&labelColor=111114" alt="Karo v0.2.0 Apache-2.0" />
  </a>
  <a href="https://github.com/GrooveXlabs/mission-hud">
    <img src="https://img.shields.io/badge/Mission_HUD-v0.2.0_Apache--2.0-18181B?style=flat-square&labelColor=111114" alt="Mission HUD v0.2.0" />
  </a>
  <a href="https://www.bhaaratxa.com/security/">
    <img src="https://img.shields.io/badge/Security-RFC_9116_·_Strict_CSP-18181B?style=flat-square&labelColor=111114" alt="Security Posture" />
  </a>
  <a href="mailto:admin@bhaaratxa.com">
    <img src="https://img.shields.io/badge/Contact-admin%40bhaaratxa.com-18181B?style=flat-square&labelColor=111114" alt="Contact" />
  </a>
</div>

---

### Executive Overview

Principal Systems Architect and founder at **[BhaaratXa Technologies](https://www.bhaaratxa.com/)** (`Chandigarh, India`), building custom multi-tenant ERP and cloud systems inside client VPCs, hardening production AI and MCP workflows, and publishing open-source verification and engineering tools under **GrooveXlabs**.

* **Commercial Engineering ([bhaaratxa.com](https://www.bhaaratxa.com/)):** Custom enterprise platforms (`Go`, `TypeScript`, `Python`, `PostgreSQL RLS`, `Redis`), zero-markup BYOK AI gateways, and security remediation pull requests verified against reproducible exploits.
* **Open-Source Focus (`Apache-2.0` / `MIT`):** Five actively curated repositories covering isolated agent worktree runtimes, deterministic patch verification, receipt-gated visual workflows, MCP egress firewalls, and India CERT-In / DPDP triage.

---

### Flagship Open-Source Software (`$0 Apache-2.0`)

| Repository | Release & Status | Architecture & Verified Controls | Links |
|---|---|---|---|
| **[bhaaratxa-workforce](https://github.com/GrooveXlabs/bhaaratxa-workforce)** | [![CI Verification](https://github.com/GrooveXlabs/bhaaratxa-workforce/actions/workflows/ci.yml/badge.svg)](https://github.com/GrooveXlabs/bhaaratxa-workforce/actions/workflows/ci.yml) ![Apache-2.0](https://img.shields.io/badge/Apache--2.0-v0.3.2-10B981?style=flat-square&labelColor=111114) | Desktop + portable CLI (`bw`) isolating parallel coding agents in per-task `bw/<agentId>/<taskId>` Git worktrees with write-only Windows DPAPI key custody, `shell:false` containment, HMAC-SHA256 `.bhaaratxa/audit/exec.jsonl`, SLSA build provenance, and 80 passing Vitest checks across 16 suites. | [Workforce Page](https://www.bhaaratxa.com/workforce/) · [Docs](https://www.bhaaratxa.com/workforce/docs/) · [v0.3.2 Release](https://github.com/GrooveXlabs/bhaaratxa-workforce/releases/tag/v0.3.2) |
| **[karo](https://github.com/GrooveXlabs/karo)** | ![Apache-2.0](https://img.shields.io/badge/Apache--2.0-v0.2.0-10B981?style=flat-square&labelColor=111114) | Scope-locked AppSec workbench (`CLI + Electron Desktop`): 16-rule `ScopeEngine`, DNS-pinned `ValidatingEgressProxy`, 5x `AssertionEngine` replays across 10 bypass classes, two-way SARIF 2.1.0, `Ed25519 + NIST FIPS 204 ML-DSA-65` evidence bundles, 175 checks across 41 suites, and `>= 80%` StrykerJS mutation threshold across 15 core modules. | [Karo Page](https://www.bhaaratxa.com/karo/) · [Architecture](https://github.com/GrooveXlabs/karo/blob/main/ARCHITECTURE.md) · [CI Spec](https://github.com/GrooveXlabs/karo/blob/main/.github/workflows/ci.yml) |
| **[mission-hud](https://github.com/GrooveXlabs/mission-hud)** | [![CI Verification](https://github.com/GrooveXlabs/mission-hud/actions/workflows/ci.yml/badge.svg)](https://github.com/GrooveXlabs/mission-hud/actions/workflows/ci.yml) ![Apache-2.0](https://img.shields.io/badge/Apache--2.0-v0.2.0-18181B?style=flat-square&labelColor=111114) | Always-on-top Electron companion HUD & Stdio MCP bridge featuring `<iframe sandbox="allow-scripts">` (`connect-src 'none'`) canvas rendering, `xstate` v5 + `@xyflow/react` workflow simulation, `timingSafeEqual` loopback auth, and SHA-256 `GateReceipt` verification. | [Architecture](https://github.com/GrooveXlabs/mission-hud/blob/main/ARCHITECTURE_MAP.md) · [Tag v0.2.0](https://github.com/GrooveXlabs/mission-hud/releases/tag/v0.2.0) |

---

### Core Architecture Map

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg" />
    <img alt="GrooveXlabs Verified Open-Source & Cloud Security Topology" src="./assets/architecture-dark.svg" width="100%" />
  </picture>
</div>

---

### Supporting Open-Source Engineering (`MIT`)

| Repository | Focus | Verified Scope | CI & License |
|---|---|---|---|
| **[groovewall](https://github.com/GrooveXlabs/groovewall)** | MCP Runtime Proxy | Zero-trust runtime proxy enforcing tool-call policy boundaries and egress guards for Model Context Protocol (MCP) servers (`Python`, `pytest`). | [![GrooveWall CI](https://github.com/GrooveXlabs/groovewall/actions/workflows/ci.yml/badge.svg)](https://github.com/GrooveXlabs/groovewall/actions/workflows/ci.yml) `MIT` |
| **[certin-sentinel](https://github.com/GrooveXlabs/certin-sentinel)** | Compliance Triage | Cyber incident triage, MITRE ATT&CK classification, and 6-hour India CERT-In / DPDP structured reporting automation (`Python`, `pytest`). | [![CERT-In Sentinel CI](https://github.com/GrooveXlabs/certin-sentinel/actions/workflows/ci.yml/badge.svg)](https://github.com/GrooveXlabs/certin-sentinel/actions/workflows/ci.yml) `MIT` |

---

### Platform, Portfolio & Research (`www.bhaaratxa.com`)

* **[BhaaratXa Products (`/products/`)](https://www.bhaaratxa.com/products/)** - Unified distribution hub for **Workforce** (`$0 Apache-2.0`) and **Karo** (`$0 Apache-2.0`).
* **[Selected Builds (`/`)](https://www.bhaaratxa.com/#portfolio)** - Inspectable product architectures, Zero-Markup BYOK LLM & MCP Gateway blueprints, and multi-tenant PostgreSQL RLS + Redis NX stacks.
* **[Engineering Insights (`/insights/`)](https://www.bhaaratxa.com/insights/)** - Deep dives covering stacked Git worktree isolation, 10-class bypass sweeps with `ML-DSA-65`, zero-markup BYOK routing, and strict web release invariants.
* **[Security Posture (`/security/`)](https://www.bhaaratxa.com/security/)** - Strict `'self'` Content Security Policy, DNSSEC (`KeyTag 2371`), `X-Frame-Options: DENY`, HSTS, and RFC 9116 [`/.well-known/security.txt`](https://www.bhaaratxa.com/.well-known/security.txt).

---

### Production Engineering Stack

* **Languages & Runtimes:** `TypeScript`, `Node.js`, `Go`, `Python`, `Electron`, `React`, `PostgreSQL`, `Redis`
* **Cloud & Edge:** `AWS (VPC, IAM, WAF)`, `Cloudflare Pages`, `Docker`, `Playwright`
* **Security Invariants:** Row-Level Security (`RLS`), Redis `SetNX` idempotency, OS credential custody (`DPAPI` / `safeStorage`), SSRF host pinning, `shell:false` execution, and signed `Ed25519 + ML-DSA-65` bundles.

---

<div align="center">
  <sub>
    <strong>Rohit Sharma</strong> · Founder &amp; Principal Systems Architect, <a href="https://www.bhaaratxa.com/">BhaaratXa Technologies</a> ·
    <a href="mailto:admin@bhaaratxa.com">admin@bhaaratxa.com</a> ·
    <a href="https://www.bhaaratxa.com/consulting/">Book Architecture Call</a>
  </sub>
</div>
