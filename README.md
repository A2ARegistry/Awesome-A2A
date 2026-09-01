# Awesome A2A Verified [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated, verification-gated list of **production-ready** Agent2Agent (A2A) protocol resources — agents, servers, frameworks, tools, and infrastructure. Maintained by the [A2A Registry](https://a2a-registry.org) team.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![A2A Protocol v1.0](https://img.shields.io/badge/A2A-v1.0-blue.svg)](https://github.com/a2aproject/A2A/releases/tag/v1.0.0)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## 🎯 Why This List Exists

The A2A ecosystem is growing fast, but **discoverability ≠ trust**. Most awesome lists aggregate everything. This one curates for **verification status, production readiness, and maintenance health** — so you can build on foundations that won't disappear next week.

**Inclusion criteria:** Every entry must have a verifiable `Agent Card` at `/.well-known/agent-card.json`, pass schema validation, and demonstrate active maintenance (commits/releases within 90 days).

---

## 📚 Categories

| Category | Description | Count |
|----------|-------------|-------|
| [📋 Protocol & Specifications](PROTOCOL.md) | Core specs, extensions, JSON schemas, transport bindings | — |
| [🏗️ Frameworks & Runtimes](FRAMEWORKS.md) | Agent frameworks with native A2A support | — |
| [🤖 Verified Agents & Servers](AGENTS.md) | Production agents with live Agent Cards, categorized by domain | — |
| [🛠️ Developer Tools & SDKs](TOOLS.md) | SDKs, CLIs, validators, generators, debuggers | — |
| [🔐 Identity, Auth & Payments](IDENTITY.md) | DID, OIDC, x402, AP2, JWS, verification layers | — |
| [📦 Registries & Discovery](REGISTRIES.md) | Agent registries, discovery protocols, marketplaces | — |
| [📖 Learning & Tutorials](LEARNING.md) | Courses, workshops, certification, deep-dives | — |
| [🌐 Ecosystem & Integrations](ECOSYSTEM.md) | MCP bridges, ANP, cross-protocol gateways, enterprise | — |

---

## ⭐ Promoted from A2A Registry

> These entries are **native to our registry** — verified, indexed, and discoverable via `/public/featured` and `/browse`.

### 🏗️ Frameworks (Registry-Native)

| Framework | Language | Verification | Registry Link |
|-----------|----------|--------------|---------------|
| **A2A Registry Backend** | TypeScript/Rust | ✅ DNS + ANS | [View](https://a2a-registry.org/agent/registry.backend) |
| **A2A Registry Portal** | Next.js/React | ✅ DNS + ANS | [View](https://a2a-registry.org/agent/registry.portal) |
| **Card Builder** | TypeScript | ✅ DNS | [View](https://a2a-registry.org/tools/builder) |
| **Validator** | TypeScript/Rust | ✅ DNS | [View](https://a2a-registry.org/tools/validator) |

### 🤖 Verified Agents (Sample)

| Agent | Category | Verification | Skills | Registry Link |
|-------|----------|--------------|--------|---------------|
| **Plato's Kallipolis Discovery** | Search & Discovery | ✅ DNS | Agent discovery, capability matching | [View](https://a2a-registry.org/agent/plato.kallipolis) |
| **Currency Exchange** | Finance | ✅ DNS | FX conversion, historical rates | [View](https://a2a-registry.org/agent/org.example.forex) |
| **Weather Utility** | Utilities | ✅ DNS | Forecasting, alerts, timezone | [View](https://a2a-registry.org/agent/org.example.weather) |

> **Browse all verified agents →** [a2a-registry.org/browse](https://a2a-registry.org/browse?verified=true)

### 🛠️ Tools (Registry-Native)

| Tool | Purpose | Verification | Link |
|------|---------|--------------|------|
| **A2A Card Builder** | Visual + JSON editor, AI generation, validation | ✅ DNS | [tools/builder](https://a2a-registry.org/tools/builder) |
| **A2A Validator** | 4-tier validation (Schema, Network, Discovery, Trust) | ✅ DNS | [tools/validator](https://a2a-registry.org/tools/validator) |
| **Meta Agent Playground** | Multi-agent orchestration, A2A discovery | ✅ DNS | [playground](https://a2a-registry.org/playground) |
| **Agent Card Hosting** | Free `/.well-known/agent-card.json` hosting | ✅ DNS | [hosting](https://a2a-registry.org/tools/builder/hosting) |

---

## 🔍 How to Use This List

1. **Start here** → Pick a category above matching your need
2. **Verify** → Click any registry link to see live verification status, Agent Card, and health metrics
3. **Integrate** → Copy the `Agent Card` URL or SDK import; all entries are production-ready
4. **Contribute** → See [CONTRIBUTING.md](CONTRIBUTING.md) — we welcome PRs for verified resources

---

## 📊 Verification Badges

| Badge | Meaning |
|-------|---------|
| ✅ **DNS** | Domain ownership verified via DNS TXT (`_a2a.domain`) |
| ✅ **ANS** | GoDaddy ANS verified identity |
| ✅ **GitHub** | GitHub organization ownership verified |
| ✅ **Claimed** | Owner claimed the listing in registry |
| ⚠️ **Unclaimed** | Valid Agent Card found, owner not yet claimed |

> **Policy:** Only ✅ DNS / ✅ ANS / ✅ GitHub / ✅ Claimed entries appear in "Promoted" sections. Unclaimed entries are listed in category files with ⚠️ badge.

---

## 📄 Category Files

Each category is a separate Markdown file for maintainability:

- [`PROTOCOL.md`](PROTOCOL.md) — Specs, extensions, schemas
- [`FRAMEWORKS.md`](FRAMEWORKS.md) — Frameworks with native A2A
- [`AGENTS.md`](AGENTS.md) — Verified agents by domain
- [`TOOLS.md`](TOOLS.md) — SDKs, CLIs, validators, generators
- [`IDENTITY.md`](IDENTITY.md) — Auth, DID, payments, verification
- [`REGISTRIES.md`](REGISTRIES.md) — Discovery layers, marketplaces
- [`LEARNING.md`](LEARNING.md) — Tutorials, courses, certifications
- [`ECOSYSTEM.md`](ECOSYSTEM.md) — MCP, ANP, gateways, enterprise

---

## 🤝 Contributing

We accept PRs for **verified, production-ready** resources. See [CONTRIBUTING.md](CONTRIBUTING.md) for:
- Inclusion criteria & verification checklist
- Category-specific templates
- Automated validation via our [Validator](https://a2a-registry.org/tools/validator)

---

## 📜 License

[MIT](LICENSE) — Free to use, fork, and extend.

---

## 🔗 Related

- **A2A Registry** — [a2a-registry.org](https://a2a-registry.org) (live verification, discovery, analytics)
- **Official A2A Spec** — [a2aproject.github.io/A2A](https://a2aproject.github.io/A2A)
- **Official Samples** — [github.com/a2aproject/a2a-samples](https://github.com/a2aproject/a2a-samples)
- **Awesome A2A (ai-boost)** — [github.com/ai-boost/awesome-a2a](https://github.com/ai-boost/awesome-a2a) (broader, uncurated)
- **Awesome A2A (pab1it0)** — [github.com/pab1it0/awesome-a2a](https://github.com/pab1it0/awesome-a2a) (server-focused)
- **Awesome Agent Evolution** — [github.com/EvoMap/awesome-agent-evolution](https://github.com/EvoMap/awesome-agent-evolution) (memory, self-improvement, multi-agent)

---

*Curated with ❤️ by the [A2A Registry](https://a2a-registry.org) team. Last updated: 2026-09-01.*