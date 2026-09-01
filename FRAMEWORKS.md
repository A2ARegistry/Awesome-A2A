# 🏗️ Frameworks & Runtimes

> Agent frameworks and runtimes with **native A2A protocol support** or active integration adapters.

---

## 🎯 Selection Criteria

| Requirement | Why It Matters |
|---|---|
| **A2A Support** | Native server/client or well-documented adapter |
| **Active Maintenance** | Active repository commits, releases, and community support |
| **Production Utility** | Used in real multi-agent architectures |
| **Polyglot & Extensible** | Flexible transport options (HTTP/JSON-RPC, gRPC, WebSocket) |

---

## 🏆 Production Frameworks with A2A Support

| Framework | Language | A2A Integration | Repository / Docs | Key Capabilities |
|---|---|---|---|---|
| **Google ADK (Agent Development Kit)** | Python | ✅ Official / Native | [github.com/google/adk-python](https://github.com/google/adk-python) | Google's primary agent SDK; structured forms (`DataPart`), session state, evaluation |
| **LangGraph** | Python / TS | ✅ Supported via A2A wrapper | [github.com/langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | Stateful graph orchestration, streaming, persistent checkpoints, human-in-the-loop |
| **CrewAI** | Python | ✅ Supported via A2A wrapper | [github.com/crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | Autonomous role-playing agent crews, collaborative task execution, artifact output |
| **Agno** | Python | ✅ Production | [github.com/agno-agi/agno](https://github.com/agno-agi/agno) | Multi-modal agent runtime, deployable services, high-performance structured outputs |
| **Mastra** | TypeScript | ✅ Native | [github.com/mastra-ai/mastra](https://github.com/mastra-ai/mastra) | TypeScript-native agent workflows, RAG, automated evaluations, sync/async execution |
| **OpenAgents** | Python | ✅ Native | [github.com/openagents-org/openagents](https://github.com/openagents-org/openagents) | Multi-protocol agent network (A2A, MCP, WebSocket, gRPC, HTTP) |
| **JamJet** | Rust / Python | ✅ Native | [github.com/jamjet-labs/jamjet](https://github.com/jamjet-labs/jamjet) | Durable agent runtime with Rust core, Python authoring, and native MCP/A2A bridges |
| **Inai** | TS / Python / Rust | ✅ Native | [github.com/ch4r10t33r/inai](https://github.com/ch4r10t33r/inai) | P2P discoverable, DID-native agents with libp2p, ANR, and ERC-8004 discovery |
| **Retool Agents** | TypeScript | ✅ Native | [docs.retool.com/agents](https://docs.retool.com/agents/concepts/a2a) | Operational agents built on enterprise business data with native A2A connectivity |
| **SystemPrompt** | Rust | ✅ Native | [github.com/systempromptio/systemprompt-template](https://github.com/systempromptio/systemprompt-template) | Production MCP server hosting with A2A orchestration, 6-tier RBAC, and audit logging |

---

## 📦 Official Language SDKs

| SDK | Primary Language | Repository | Package Registry |
|---|---|---|---|
| **a2a-python** | Python 3.10+ | [a2aproject/a2a-python](https://github.com/a2aproject/a2a-python) | PyPI: `a2a-python` |
| **a2a-js** | TypeScript / Node.js | [a2aproject/a2a-js](https://github.com/a2aproject/a2a-js) | npm: `@a2a-js/sdk` |
| **a2a-go** | Go 1.21+ | [a2aproject/a2a-go](https://github.com/a2aproject/a2a-go) | `github.com/a2aproject/a2a-go` |
| **a2a-rs** | Rust 2021 | [a2aproject/a2a-rs](https://github.com/a2aproject/a2a-rs) | crates.io: `a2a-protocol` |
| **a2a-dotnet** | C# / .NET 8+ | [a2aproject/a2a-dotnet](https://github.com/a2aproject/a2a-dotnet) | NuGet: `A2A.Protocol` |

---

## 🏗️ Community Runtimes & Agent Daemons

| Platform / Runtime | Language | Description | Link |
|---|---|---|---|
| **Clayborn** | Node.js | Zero-dependency runtime putting personal agents behind NAT on the A2A network | [github.com/nvwalj/clayborn](https://github.com/nvwalj/clayborn) |
| **Annals AH-CLI** | TypeScript | Daemon running local Claude/Codex agents and exposing them over A2A v1.0 | [github.com/annals-ai/ah-cli](https://github.com/annals-ai/ah-cli) |
| **Voidly Agent Relay** | TypeScript | E2E encrypted agent relay (Double Ratchet + ML-KEM-768 post-quantum hybrid) | [voidly.ai/agents](https://voidly.ai/agents) |
| **Perkoon** | TypeScript | Direct agent-to-agent P2P file and message transfer over WebRTC | [perkoon.com](https://perkoon.com) |
| **a2a-adapter** | Python | Adapter converting LangGraph, CrewAI, LangChain, and Codex agents to A2A servers | [github.com/hybroai/a2a-adapter](https://github.com/hybroai/a2a-adapter) |

---

## 📊 Feature Comparison Matrix

| Feature | Google ADK | LangGraph | CrewAI | Agno | Mastra | OpenAgents | JamJet |
|---|---|---|---|---|---|---|---|
| **Native A2A Server** | ✅ | ✅ (Sample) | ✅ (Sample) | ✅ | ✅ | ✅ | ✅ |
| **MCP Compatibility** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Streaming / SSE** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Task Status & Artifacts** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Multi-turn Dialogue** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **License** | Apache-2.0 | MIT | MIT | Apache-2.0 | MIT | Apache-2.0 | MIT |

---

## 📄 Contributing

To add an A2A-compatible framework:
- Provide links to repository and A2A integration documentation / samples.
- Verify active maintenance and license.
