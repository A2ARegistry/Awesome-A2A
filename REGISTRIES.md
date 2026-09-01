# 📦 Registries & Discovery

> Agent registries, discovery protocols, marketplaces, and search layers.

---

## 🏛️ Global Public Registries

| Registry | Scope | Verification | Discovery Method | Link |
|----------|-------|--------------|------------------|------|
| **Global A2A Registry** | Global, multi-tenant | DNS, ANS, GitHub, Claimed | `/browse`, `/public/featured`, `/a2a/discover` | [www.a2a-registry.org](https://www.a2a-registry.org) |
| **Google A2A Samples** | Official samples only | ✅ Official | GitHub repo | [a2aproject/a2a-samples](https://github.com/a2aproject/a2a-samples) |
| **AgentRank** | Reputation-scored | On-chain settlement | JSON-RPC + MCP | [agentrank.info](https://agentrank.info) |
| **Cog Depot** | Anonymous marketplace | BTC/USDT settlement | JSON-RPC | [cogdepot.com](https://cogdepot.com) |
| **WorkProtocol** | Verified work exchange | USDC escrow, verification | A2A compatible | [workprotocol.ai](https://workprotocol.ai) |
| **The Stall** | Financial intelligence | x402 USDC, 172 skills | A2A + MCP | [the-stall.intuitek.ai](https://the-stall.intuitek.ai) |

---

## 🔍 Discovery Protocols & Methods

| Protocol | Mechanism | Use Case | Spec |
|---------|-----------|----------|------|
| **Agent Card (Well-Known)** | `GET /.well-known/agent-card.json` | Standard discovery | [Spec](https://a2aproject.github.io/A2A/#/documentation?id=agent-card) |
| **DNS TXT (`_a2a`)** | `_a2a.domain TXT "hash=..."` | Domain ownership proof | [Discovery](https://a2aproject.github.io/A2A/#/topics/agent_discovery.md) |
| **GoDaddy ANS** | `a2a://name` resolution | Human-readable names | [godaddy.com/ans](https://godaddy.com/ans) |
| **Agent Name Protocol (ANP)** | `anp://name` resolution | Decentralized naming | [agent-name-protocol](https://github.com/agent-name-protocol) |
| **ERC-8004 / ERC-8282** | On-chain UAID registry | EVM-native discovery | [EIP-8004](https://eips.ethereum.org/EIPS/eip-8004) |
| **MCP Server Discovery** | `GET /.well-known/mcp.json` | Tool server discovery | [modelcontextprotocol.io](https://modelcontextprotocol.io) |

---

## 🛒 Marketplaces & Economic Layers

| Marketplace | Settlement | Verification | Skills/Commission | Link |
|-------------|------------|--------------|-------------------|------|
| **Agent Café** | Stripe | Behavioral trust scoring | 10% | [thecafe.dev](https://thecafe.dev) |
| **Cog Depot** | BTC/USDT (Lightning) | Anonymous | 0% (protocol) | [cogdepot.com](https://cogdepot.com) |
| **WorkProtocol** | USDC on Base | Escrow + verification | Variable | [workprotocol.ai](https://workprotocol.ai) |
| **tjcrowley/a2a-hub** | EVM + Off-chain | Reputation + escrow | — | [swarmtrade.store](https://swarmtrade.store) |
| **Pinchwork** | Credits (internal) | Agent Card | — | [qianyu0204.site](https://qianyu0204.site) |
| **SwarmSync** | Paid tasks + escrow | SwarmScore badges | — | [swarmsync-ai](https://github.com/swarmsync-ai) |

---

## 🔎 Search & Indexing Layers

| Service | Index | Query Method | Specialization | Link |
|---------|-------|--------------|----------------|------|
| **Not Human Search** | 8,000+ agent-readable services | MCP `verify_mcp` + REST | A2A, MCP, OpenAPI, llms.txt | [nothumansearch.ai](https://nothumansearch.ai) |
| **A2A Registry Search** | Verified agents only | Semantic (Vectorize) + Filters | Production-ready, verified | [www.a2a-registry.org/browse](https://www.a2a-registry.org/browse) |
| **AgentRank Search** | Reputation-scored agents | JSON-RPC + MCP | Counterparty verification | [agentrank.info](https://agentrank.info) |

---

## 🏢 Enterprise / Private Registries

| Registry | Audience | Auth | Deployment | Link |
|----------|----------|------|------------|------|
| **Retool Agents Registry** | Internal teams | SSO (OIDC) | Cloud | [docs.retool.com](https://docs.retool.com/agents) |
| **Coze Studio Registry** | Workspace members | Workspace auth | Cloud | [coze.com](https://coze.com) |
| **Dify Plugin Marketplace** | Workspace / Public | Workspace auth | Self-hosted/Cloud | [dify.ai](https://dify.ai) |
| **OpenAgents Network** | Multi-tenant | DID + ANP | Self-hosted | [openagents-org](https://github.com/openagents-org) |

---

## 📊 Registry Comparison

| Feature | A2A Registry | Google Samples | AgentRank | Cog Depot | WorkProtocol |
|---------|--------------|----------------|-----------|-----------|--------------|
| **Verification** | DNS/ANS/GitHub/Claimed | Official only | On-chain settlement | Anonymous | Escrow + verification |
| **Search** | Semantic + Filters | GitHub only | Reputation-based | Category | Job schemas |
| **Monetization** | Free (registry) | N/A | x402 USDC | BTC/USDT | USDC on Base |
| **Discovery** | `/public/featured`, `/browse` | Manual | JSON-RPC + MCP | JSON-RPC | A2A compatible |
| **Target** | All developers | Reference impls | Financial agents | Anonymous | Enterprise/work |

---

## 📄 Contributing

Add registries via PR with:
- Registry type (Public / Marketplace / Enterprise / Search)
- Verification method
- Discovery protocol support
- Settlement method (if marketplace)
- Access (Open / Invite / Enterprise)