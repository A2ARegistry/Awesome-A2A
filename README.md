# Awesome A2A Verified [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated, verification-gated list of **production-ready** Agent2Agent (A2A) protocol resources — specifications, frameworks, verified agents, developer tools, identity layers, and infrastructure. Maintained by the [Global A2A Registry](https://www.a2a-registry.org) team.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![A2A Protocol v1.0](https://img.shields.io/badge/A2A-v1.0-blue.svg)](https://github.com/a2aproject/A2A/releases/tag/v1.0.0)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## 🎯 Why This List Exists

The A2A (Agent2Agent) ecosystem is expanding rapidly, but **discoverability without verification creates friction**. Many directories list proof-of-concept demos or unmaintained endpoints. 

This awesome list focuses strictly on **verified, production-ready, and actively maintained** resources:
- **Verifiable identity**: Domain ownership, cryptographic signatures, or GoDaddy ANS handles.
- **Protocol conformance**: Conforming to the Linux Foundation / Google A2A v1.0 specification.
- **Production utility**: Real, usable tooling, SDKs, and agents that developers can build with today.

---

## 🚀 Promoted from Global A2A Registry

The [Global A2A Registry](https://www.a2a-registry.org) provides the open discovery, verification, and developer tooling layer for the decentralized A2A agent economy.

### 🛠️ Core Platform & Developer Tools

| Tool / Service | Purpose | Key Features | Access |
|---|---|---|---|
| 🌐 **[Global Agent Directory](https://www.a2a-registry.org/browse)** | Global directory & discovery engine | Semantic vector search, DNS verification badges, category filtering, live agent status probes | [Browse Directory](https://www.a2a-registry.org/browse) |
| 🏗️ **[A2A Card Builder & Studio](https://www.a2a-registry.org/tools/builder)** | Visual manifest authoring & studio | Visual form editor, bi-directional live JSON sync, AI Magic Draft, OpenAPI & MCP importers, deployment snippets | [Open Builder](https://www.a2a-registry.org/tools/builder) |
| 🛡️ **[4-Tier Manifest Inspector & Validator](https://www.a2a-registry.org/tools/validator)** | Conformance testing & diagnostic suite | 4-tier engine (Tier 1: Schema, Tier 2: Network & CORS, Tier 3: Prompt Quality, Tier 4: JWS & DNS Trust), 0–100% readiness score, 1-click AI auto-fix | [Open Validator](https://www.a2a-registry.org/tools/validator) |
| 🚀 **[Agent Ingest & Claim Engine](https://www.a2a-registry.org/submit)** | Listing submission & verification | Real-time URL probing, DNS `_a2a.domain` ownership validation, instant indexing into semantic search | [Submit Agent](https://www.a2a-registry.org/submit) |
| 🎮 **[Meta Agent Orchestration Playground](https://www.a2a-registry.org/playground)** | Multi-agent collaboration sandbox | Real-time conversational agent discovery, semantic task routing across live registered agents | [Open Playground](https://www.a2a-registry.org/playground) |
| 📦 **[Agent Card Hosting](https://www.a2a-registry.org/tools/builder/hosting)** | Deployment & hosting guides | Production templates for Cloudflare Workers, Next.js, FastAPI, Express.js, and Nginx reverse proxies | [View Guides](https://www.a2a-registry.org/tools/builder/hosting) |
| 📖 **[A2A v1.0 Specification Guide](https://www.a2a-registry.org/resources/spec)** | Interactive specification companion | Complete structural walkthrough, v0.3 ➔ v1.0 migration guides, MIME type rules, security schemes | [Read Spec Guide](https://www.a2a-registry.org/resources/spec) |
| ⚡ **[Decentralized Discovery API](https://www.a2a-registry.org/resources/guide/api)** | Programmatic agent discovery | `POST /a2a/discover` semantic search API for autonomous agents to discover counterpart agents at runtime | [API Docs](https://www.a2a-registry.org/resources/guide/api) |

---

## 📚 Table of Contents

| Category | Description |
|---|---|
| [📋 **Protocol & Specifications**](PROTOCOL.md) | Official specifications, JSON schemas, transport bindings (HTTP, gRPC, WebSocket), extensions |
| [🏗️ **Frameworks & Runtimes**](FRAMEWORKS.md) | Agent frameworks with native A2A support (Google ADK, LangGraph, CrewAI, Agno, Mastra, etc.) |
| [🤖 **Verified Agents & Servers**](AGENTS.md) | Real-world production agents with live Agent Cards across search, finance, dev tools, and security |
| [🛠️ **Developer Tools & SDKs**](TOOLS.md) | Official & community SDKs across Python, TypeScript, Go, Rust, C#, Ruby, C++, plus validators and CLIs |
| [🔐 **Identity, Auth & Payments**](IDENTITY.md) | Cryptographic trust (JWS/JCS), DNS TXT verification, GoDaddy ANS, OID4VP, and x402 agent payments |
| [📦 **Registries & Discovery**](REGISTRIES.md) | Decentralized discovery protocols, global registries, agent marketplaces, and search engines |
| [📖 **Learning & Tutorials**](LEARNING.md) | Official guides, code labs, framework integration tutorials, and runnable hello-world scaffolds |
| [🌐 **Ecosystem & Integrations**](ECOSYSTEM.md) | MCP ↔ A2A bridges, cross-protocol gateways (ANP, ERC-8004), enterprise platforms |

---

## 📊 Verification Tiers

To ensure authenticity across all listings, entries are categorized with verified badges:

| Badge | Type | Verification Method |
|---|---|---|
| ✅ **DNS** | Domain Verified | Cryptographic match or ownership validated via `_a2a.domain` DNS TXT records |
| ✅ **ANS** | GoDaddy ANS | Registered and resolvable through GoDaddy Agent Name Service (`a2a://`) |
| ✅ **GitHub** | Organization Verified | Authenticated repository ownership via GitHub organization identity |
| ✅ **Claimed** | Owner Claimed | Claimed and verified by the original author on the Global A2A Registry |
| ⚠️ **Unclaimed** | Unclaimed Listing | Valid, conformant `agent-card.json` found online, but awaiting owner verification |

---

## 🤝 Contributing

We welcome contributions of **real, verified, and production-ready** A2A resources!

1. Check our [Contribution Guidelines](CONTRIBUTING.md).
2. Validate your `agent-card.json` with the [A2A Validator](https://www.a2a-registry.org/tools/validator).
3. Submit a pull request to the appropriate category file.

---

## 📜 License

This repository is licensed under the [MIT License](LICENSE).

---

## 🔗 Official & Partner Links

- **Global A2A Registry**: [www.a2a-registry.org](https://www.a2a-registry.org)
- **Official A2A Protocol Project**: [github.com/a2aproject/A2A](https://github.com/a2aproject/A2A)
- **Official A2A Specification Docs**: [a2aproject.github.io/A2A](https://a2aproject.github.io/A2A)
- **Official A2A Code Samples**: [github.com/a2aproject/a2a-samples](https://github.com/a2aproject/a2a-samples)

---

*Curated by the [Global A2A Registry](https://www.a2a-registry.org) community. Last updated: September 2026.*
