# 📋 Protocol & Specifications

> Core A2A protocol specifications, extensions, JSON schemas, and transport bindings.

---

## 📜 Official Specifications

| Resource | Version | Status | Description |
|----------|---------|--------|-------------|
| [A2A Protocol v1.0](https://github.com/a2aproject/A2A/releases/tag/v1.0.0) | 1.0.0 | ✅ Stable | First stable release — HTTP/JSON-RPC 2.0, SSE, Agent Cards, Tasks, Artifacts |
| [A2A Protocol v1.0.1](https://github.com/a2aproject/A2A/releases/tag/v1.0.1) | 1.0.1 | ✅ Stable | Patch: HTTP binding, transcoding error, TaskStatus fixes |
| [Technical Documentation](https://a2aproject.github.io/A2A/#/documentation) | 1.0 | ✅ Live | Full spec: actors, transport, auth, core objects, Agent Card, discovery |
| [JSON Schema](https://github.com/a2aproject/A2A/tree/main/specification/json) | 1.0 | ✅ Stable | Raw JSON schemas for all A2A structures |

---

## 🔌 Transport Bindings

| Binding | Protocol | Status | Repo |
|---------|----------|--------|------|
| **HTTP + JSON-RPC 2.0** | `JSONRPC` | ✅ Standard | Built-in |
| **HTTP + JSON** | `HTTP+JSON` | ✅ Standard | Built-in |
| **gRPC** | `GRPC` | ✅ Standard | Built-in |
| **SLIMRPC** | `slimrpc` | 🧪 Experimental | [a2aproject/experimental-cpb-slimrpc](https://github.com/a2aproject/experimental-cpb-slimrpc) |
| **WebSocket** | `websocket` | ✅ Standard | Built-in |

---

## 🔐 Official Extensions

| Extension | Purpose | Status | Repo |
|-----------|---------|--------|------|
| **OID4VP In-Task Auth** | JIT authorization via verifiable presentations | 🧪 Experimental | [a2aproject/experimental-ext-oid4vp-auth](https://github.com/a2aproject/experimental-ext-oid4vp-auth) |
| **x402 Payments** | On-chain micropayments over A2A | 🧪 Experimental | [google-agentic-commerce/a2a-x402](https://github.com/google-agentic-commerce/a2a-x402) |
| **GEP MCP Server** | Genome Evolution Protocol via MCP | 🧪 Experimental | [EvoMap/gep-mcp-server](https://github.com/EvoMap/gep-mcp-server) |

---

## 📦 JSON Schema Definitions

| Schema | Description | Link |
|--------|-------------|------|
| `AgentCard` | Agent identity, capabilities, skills, endpoints | [schema](https://github.com/a2aproject/A2A/blob/main/specification/json/agent-card.json) |
| `Task` | Task lifecycle, status, artifacts | [schema](https://github.com/a2aproject/A2A/blob/main/specification/json/task.json) |
| `Message` | Inter-agent communication units | [schema](https://github.com/a2aproject/A2A/blob/main/specification/json/message.json) |
| `Part` | Content units (Text, File, Data) | [schema](https://github.com/a2aproject/A2A/blob/main/specification/json/part.json) |
| `Artifact` | Task output containers | [schema](https://github.com/a2aproject/A2A/blob/main/specification/json/artifact.json) |
| `PushNotificationConfig` | Webhook/push setup | [schema](https://github.com/a2aproject/A2A/blob/main/specification/json/push-notification.json) |

---

## 🛡️ Enterprise & Security Topics

| Topic | Description | Link |
|-------|-------------|------|
| **Enterprise Readiness** | Auth, privacy, monitoring, compliance | [docs](https://a2aproject.github.io/A2A/#/topics/enterprise_ready.md) |
| **Agent Discovery** | How clients find Agent Cards | [docs](https://a2aproject.github.io/A2A/#/topics/agent_discovery.md) |
| **Push Notifications** | Webhook/SSE delivery semantics | [docs](https://a2aproject.github.io/A2A/#/topics/push_notifications.md) |
| **Key Principles** | Design philosophy | [docs](https://a2aproject.github.io/A2A/#/documentation?id=key-principles) |

---

## 🔗 Related Protocols

| Protocol | Relationship | Link |
|----------|--------------|------|
| **MCP (Model Context Protocol)** | Tool exposure; often bridged via A2A | [modelcontextprotocol.io](https://modelcontextprotocol.io) |
| **ANP (Agent Name Protocol)** | Decentralized identity for agents | [agent-name-protocol](https://github.com/agent-name-protocol) |
| **ERC-8004 / ERC-8282** | On-chain agent identity & discovery | [EIP-8004](https://eips.ethereum.org/EIPS/eip-8004) |
| **x402 / AP2** | Agentic payments (HTTP 402, Google Agentic Payments) | [x402](https://x402.org) / [AP2](https://github.com/google-agentic-commerce/ap2) |

---

## 📄 Contributing

Add new protocol resources via PR to `PROTOCOL.md` with:
- Official status (✅ Standard / 🧪 Experimental / 📝 Draft)
- Version/link to spec
- Transport bindings supported
- Known implementations