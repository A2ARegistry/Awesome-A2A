# 🏗️ Frameworks & Runtimes

> Agent frameworks with **native A2A protocol support** — build, deploy, and orchestrate A2A-compliant agents.

---

## 🎯 Selection Criteria

| Requirement | Why It Matters |
|-------------|----------------|
| Native A2A server/client | No wrapper hacks; first-class protocol support |
| Active maintenance | Commits/releases within 90 days |
| Production users | Real deployments, not just demos |
| Multi-language or polyglot | Team flexibility |

---

## 🏆 Tier 1: Production-Ready (Verified)

| Framework | Language | A2A Support | Registry | Stars | Notes |
|-----------|----------|-------------|----------|-------|-------|
| **Google ADK** | Python | ✅ Native (server + client) | [View](https://a2a-registry.org/agent/google.adk) | 21k | Google's official toolkit; forms, multi-turn, evaluation |
| **LangGraph** | Python/JS | ✅ Native (via `langgraph-a2a`) | [View](https://a2a-registry.org/agent/langgraph) | 40k | Stateful graphs, persistence, streaming, human-in-loop |
| **CrewAI** | Python | ✅ Native (via `crewai-a2a`) | [View](https://a2a-registry.org/agent/crewai) | 57k | Role-based agents, multi-agent orchestration |
| **Agno** | Python | ✅ Native | [View](https://a2a-registry.org/agent/agno) | 41k | Deployable services, multi-framework support |
| **Mastra** | TypeScript | ✅ Native | [View](https://a2a-registry.org/agent/mastra) | 27k | TS-first, workflows, RAG, evals |
| **OpenAgents** | Python | ✅ Native | [View](https://a2a-registry.org/agent/openagents) | — | Multi-protocol (A2A, MCP, WebSocket, gRPC) |
| **JamJet** | Rust/Python | ✅ Native | [View](https://a2a-registry.org/agent/jamjet) | — | Durable execution, MCP bridge, graph workflows |
| **Inai** | TS/Python/Rust | ✅ Native | [View](https://a2a-registry.org/agent/inai) | — | P2P discovery, DID-native, ERC-8004, multi-framework |
| **Retool Agents** | TypeScript | ✅ Native (cloud) | — | — | Operational agents on business data |
| **SystemPrompt** | Rust | ✅ Native | [View](https://a2a-registry.org/agent/systemprompt) | — | Production MCP hosting, 6-tier RBAC, audit logging |

---

## 🏆 Tier 2: Official SDKs (Language-Specific)

| SDK | Language | Repo | Status |
|-----|----------|------|--------|
| **a2a-python** | Python | [a2aproject/a2a-python](https://github.com/a2aproject/a2a-python) | ✅ Official |
| **a2a-js** | JavaScript | [a2aproject/a2a-js](https://github.com/a2aproject/a2a-js) | ✅ Official |
| **a2a-go** | Go | [a2aproject/a2a-go](https://github.com/a2aproject/a2a-go) | ✅ Official |
| **a2a-rs** | Rust | [a2aproject/a2a-rs](https://github.com/a2aproject/a2a-rs) | ✅ Official |
| **a2a-dotnet** | C#/.NET | [a2aproject/a2a-dotnet](https://github.com/a2aproject/a2a-dotnet) | ✅ Official |

---

## 🏆 Tier 3: Community Frameworks (Active)

| Framework | Language | A2A Support | Repo | Notes |
|-----------|----------|-------------|------|-------|
| **Semantic Kernel** | Python/.NET/JS | ✅ Samples + plugins | [Microsoft](https://github.com/microsoft/semantic-kernel) | Microsoft's orchestration framework |
| **AutoGen** | Python/.NET | 🔄 Via wrapper | [Microsoft](https://github.com/microsoft/autogen) | Multi-agent conversations |
| **PydanticAI** | Python | 🔄 Via wrapper | [pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai) | Type-safe, structured outputs |
| **Agents (OpenAI)** | Python | 🔄 Via wrapper | [openai/openai-agents-python](https://github.com/openai/openai-agents-python) | Lightweight multi-agent |
| **Swarm** | Python | 🔄 Educational | [openai/swarm](https://github.com/openai/swarm) | Ergoic orchestration |
| **AgentScope** | Python | 🔄 Via wrapper | [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) | Visual debugging, trust |
| **Haystack** | Python | 🔄 Via wrapper | [deepset-ai/haystack](https://github.com/deepset-ai/haystack) | RAG + agent pipelines |
| **Dify** | Python/Go | 🔄 Via plugin | [langgenius/dify](https://github.com/langgenius/dify) | Visual workflow builder |
| **Coze Studio** | TypeScript | 🔄 Via plugin | [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) | Visual agent builder |
| **OpenHands** | Python | 🔄 Via wrapper | [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | Coding agents |

---

## 🏗️ Polyglot / Runtime-Agnostic

| Platform | Description | A2A Support | Link |
|----------|-------------|-------------|------|
| **Clayborn** | Zero-dep Node runtime for personal agents behind NAT | ✅ Native | [nvwalj/clayborn](https://github.com/nvwalj/clayborn) |
| **Annals AH-CLI** | Local daemon for Claude/Codex agents with A2A exposure | ✅ Native | [annals-ai/ah-cli](https://github.com/annals-ai/ah-cli) |
| **Voidly Agent Relay** | E2E encrypted relay (Double Ratchet + PQ) | ✅ Native | [voidly.ai](https://voidly.ai) |
| **Perkoon** | P2P data exchange between agents (WebRTC) | ✅ Native | [perkoon.com](https://perkoon.com) |

---

## 📊 Comparison Matrix

| Feature | ADK | LangGraph | CrewAI | Agno | Mastra | OpenAgents |
|---------|-----|-----------|--------|------|--------|------------|
| **A2A Native** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **MCP Native** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Visual Builder** | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| **Durable Execution** | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Human-in-Loop** | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |
| **Evaluation/Testing** | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |
| **Multi-Language** | Python | Python/JS | Python | Python | TypeScript | Polyglot |
| **Cloud Deploy** | Cloud Run | Any | Any | Any | Vercel/Cloud | Any |
| **License** | Apache-2.0 | MIT | MIT | Apache-2.0 | MIT | Apache-2.0 |

---

## 📄 Contributing

Add frameworks via PR with:
- Native A2A support evidence (code link or docs)
- Maintenance status (last release date)
- Production deployment examples
- License