# 🌐 Ecosystem & Integrations

> MCP bridges, ANP, cross-protocol gateways, enterprise platforms, and adjacent standards.

---

## 🔌 MCP ↔ A2A Bridges

| Bridge | Direction | Transport | Features | Repo |
|--------|-----------|-----------|----------|------|
| **a2a-adapter** | MCP → A2A (expose tools as skills) | HTTP/JSON-RPC | LangGraph, CrewAI, LangChain, Codex, Claude Code, Ollama | [hybroai/a2a-adapter](https://github.com/hybroai/a2a-adapter) |
| **mcp-to-a2a** | MCP Manifest → A2A Agent Card | CLI + Library | Auto-generates skills from MCP tools | [a2aproject/mcp-to-a2a](https://github.com/a2aproject/mcp-to-a2a) |
| **openapi-to-a2a** | OpenAPI 3.x → A2A Agent Card | CLI + Library | REST endpoints → A2A skills | [a2aproject/openapi-to-a2a](https://github.com/a2aproject/openapi-to-a2a) |
| **Gatana** | MCP Gateway for A2A systems | Go | Access token trust, claim mapping | [gatana.ai](https://www.gatana.ai/) |
| **distributed-a2a** | Registry + Router + MCP mgmt | Python | Registry service, routing client | [Barra-Technologies/distributed_a2a](https://github.com/Barra-Technologies/distributed_a2a) |
| **Bindu** | Runtime wrapper: DID, OAuth2, x402, MCP | Python | Retries, observability, push notifications | [getbindu/Bindu](https://github.com/getbindu/Bindu) |

---

## 🌉 Cross-Protocol Gateways

| Gateway | Protocols | Purpose | Repo |
|---------|-----------|---------|------|
| **A2A x402** | A2A + x402 | On-chain micropayments over A2A | [google-agentic-commerce/a2a-x402](https://github.com/google-agentic-commerce/a2a-x402) |
| **AP2** | A2A + HTTP 402 + MPP | Google's agentic payments | [google-agentic-commerce/ap2](https://github.com/google-agentic-commerce/ap2) |
| **switchboard** | A2A + x402 | Agent-side payment transport | [kcolbchain/switchboard](https://github.com/kcolbchain/switchboard) |
| **A2A ↔ ANP** | A2A + Agent Name Protocol | Decentralized name resolution | [agent-name-protocol](https://github.com/agent-name-protocol) |
| **A2A ↔ ERC-8004** | A2A + On-chain UAID | On-chain agent identity | [EvoMap/gep-mcp-server](https://github.com/EvoMap/gep-mcp-server) |
| **SLIMRPC Binding** | A2A + SLIM | Low-latency secure transport | [a2aproject/experimental-cpb-slimrpc](https://github.com/a2aproject/experimental-cpb-slimrpc) |

---

## 🏢 Enterprise Platforms with A2A

| Platform | A2A Support | Deployment | Key Features |
|----------|-------------|------------|--------------|
| **Retool Agents** | Native | Cloud | Operational agents on business data, SSO |
| **Coze Studio** | Plugin | Cloud | Visual builder, workspace registry |
| **Dify** | Plugin | Self-hosted/Cloud | Visual workflows, plugin marketplace |
| **OpenAgents** | Native | Self-hosted | Multi-protocol (A2A, MCP, WebSocket, gRPC) |
| **Inai** | Native | Self-hosted | P2P discovery, DID-native, ERC-8004 |
| **SystemPrompt** | Native | Single binary | MCP hosting, 6-tier RBAC, audit log |
| **Voidly Agent Relay** | Native | Self-hosted | E2E encrypted (Double Ratchet + PQ), SDK |

---

## 📋 Adjacent Standards & Protocols

| Standard | Domain | A2A Relevance | Spec |
|---------|--------|---------------|------|
| **MCP (Model Context Protocol)** | Tool exposure | Primary complement; tools ↔ skills | [modelcontextprotocol.io](https://modelcontextprotocol.io) |
| **ANP (Agent Name Protocol)** | Decentralized naming | Human-readable agent names | [agent-name-protocol](https://github.com/agent-name-protocol) |
| **ERC-8004 / ERC-8282** | On-chain identity | Agent discovery on EVM | [EIP-8004](https://eips.ethereum.org/EIPS/eip-8004) |
| **x402 / MPP** | HTTP 402 micropayments | Pay-per-skill monetization | [x402.org](https://x402.org) |
| **AP2** | Agentic Payments v2 | Google's commerce layer | [google-agentic-commerce/ap2](https://github.com/google-agentic-commerce/ap2) |
| **Agent Cards (OASF)** | Agent metadata | Predecessor to A2A Agent Card | [oasf.io](https://oasf.io) |
| **OpenAPI / AsyncAPI** | API description | Can generate A2A cards | [openapis.org](https://openapis.org) |
| **JSON-RPC 2.0** | Transport | A2A default binding | [json-rpc.org](https://www.json-rpc.org) |
| **Server-Sent Events (SSE)** | Streaming | A2A default streaming | [html.spec.whatwg.org](https://html.spec.whatwg.org/multipage/server-sent-events.html) |

---

## 🤝 Community & Governance

| Body | Role | Link |
|------|------|------|
| **A2A Project (Google + Partners)** | Spec stewardship | [a2aproject](https://github.com/a2aproject) |
| **A2A Registry** | Verification, discovery, analytics | [a2a-registry.org](https://a2a-registry.org) |
| **Agent Name Protocol WG** | Decentralized naming | [agent-name-protocol](https://github.com/agent-name-protocol) |
| **Google Agentic Commerce** | Payments, x402, AP2 | [google-agentic-commerce](https://github.com/google-agentic-commerce) |
| **OpenAgents Org** | Multi-protocol platform | [openagents-org](https://github.com/openagents-org) |

---

## 📈 Ecosystem Metrics (2026-09-01)

| Metric | Value |
|--------|-------|
| **Official SDKs** | 5 (Python, JS, Go, Rust, C#) |
| **Community SDKs** | 30+ |
| **Frameworks with native A2A** | 10+ |
| **Verified agents in Registry** | 47 |
| **MCP → A2A bridges** | 6 |
| **Cross-protocol gateways** | 6 |
| **Enterprise platforms** | 7 |

---

## 📄 Contributing

Add ecosystem resources via PR with:
- Integration type (Bridge / Gateway / Platform / Standard)
- Protocols connected
- Transport methods
- Production deployments
- License