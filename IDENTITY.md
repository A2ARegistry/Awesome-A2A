# 🔐 Identity, Auth & Payments

> DID, OIDC, x402, AP2, JWS, verification layers — the trust infrastructure of A2A.

---

## 🆔 Decentralized Identity (DID)

| Solution | Method | Purpose | Repo |
|----------|--------|---------|------|
| **W3C DID Core** | `did:key` / `did:web` | Decentralized identifier resolution for autonomous agents | [w3.org/TR/did-core](https://www.w3.org/TR/did-core/) |
| **ERC-8004 / ERC-8282** | EVM | On-chain agent identity & discovery | [eips.ethereum.org](https://eips.ethereum.org/EIPS/eip-8004) |
| **ANP (Agent Name Protocol)** | `anp://` | Human-readable names → Agent Cards | [agent-name-protocol](https://github.com/agent-name-protocol) |
| **GoDaddy ANS** | `a2a://` | DNS-backed agent names | [godaddy.com/ans](https://godaddy.com/ans) |

---

## 🔑 Authentication & Authorization

| Standard | Use Case | A2A Integration | Spec |
|----------|----------|-----------------|------|
| **OAuth 2.0 / OIDC** | Delegated auth, enterprise SSO | `AgentCard.authentication` | [RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749) |
| **API Keys** | Simple service-to-service | `authentication: { "schemes": ["apiKey"] }` | Built-in |
| **JWT / mTLS** | Zero-trust, mutual auth | `authentication: { "schemes": ["bearerAuth"] }` | Built-in |
| **OID4VP (OpenID for VP)** | JIT in-task authorization | 🧪 Extension | [a2aproject/experimental-ext-oid4vp-auth](https://github.com/a2aproject/experimental-ext-oid4vp-auth) |
| **ZK-OIDC** | Privacy-preserving auth | 🧪 Experimental | [openstoa.xyz](https://openstoa.xyz) |

---

## 💳 Agentic Payments

| Protocol | Transport | Chains | Use Case | Repo |
|----------|-----------|--------|----------|------|
| **x402** | HTTP 402 + `PaymentOffer`/`Proof` | Base, Arbitrum, SKALE, Solana | Pay-per-task, micropayments | [x402.org](https://x402.org) |
| **AP2 (Agentic Payments v2)** | A2A Extension | Multi-chain | Google's agentic commerce | [google-agentic-commerce/ap2](https://github.com/google-agentic-commerce/ap2) |
| **MPP (IETF)** | HTTP 402 Standard | Any | Standardized micropayments | [ietf.org](https://datatracker.ietf.org/doc/draft-ietf-httpapi-micropayments/) |
| **A2A x402** | A2A Extension | Base, SKALE, Arbitrum | Native A2A payments | [google-agentic-commerce/a2a-x402](https://github.com/google-agentic-commerce/a2a-x402) |
| **Nano (XNO)** | Native L1 (x402 `nano:mainnet` exact) | Nano mainnet | Feel-less, sub-second settlement, zero gas / no price floor | [feeless402.com](https://feeless402.com) |

---

## ✍️ Cryptographic Verification

| Mechanism | Purpose | Location | Spec |
|-----------|---------|----------|------|
| **JWS (RFC 7515)** | Agent Card signing | `AgentCard.signatures[]` | [RFC 7515](https://datatracker.ietf.org/doc/html/rfc7515) |
| **JCS (RFC 8785)** | Canonicalization for JWS | Pre-signature | [RFC 8785](https://datatracker.ietf.org/doc/html/rfc8785) |
| **DNS TXT (`_a2a.domain`)** | Domain ↔ Agent Card binding | DNS | [Agent Discovery](https://a2aproject.github.io/A2A/#/topics/agent_discovery.md) |
| **Ed25519 Receipts** | Signed execution proofs | Per-task artifacts | [Ed25519](https://datatracker.ietf.org/doc/html/rfc8032) |

---

## 🛡️ Verification Layers (Registry-Native)

| Layer | Method | Trust Level | Registry UI |
|-------|--------|-------------|-------------|
| **DNS Verified** | `_a2a.domain` TXT matches card hash | High | ✅ Green badge |
| **ANS Verified** | GoDaddy ANS resolution + card match | High | ✅ Blue badge |
| **GitHub Verified** | Org owns repo + card in `.well-known` | Medium | ✅ Purple badge |
| **Claimed** | Owner authenticated in registry | Medium | ✅ Checkmark |
| **Unclaimed** | Valid card found, no owner auth | Low | ⚠️ Yellow badge |

> **Policy:** Only DNS/ANS/GitHub/Claimed appear in promoted sections.

---

## 🔗 Cross-Protocol Identity Bridges

| Bridge | From → To | Status | Repo |
|--------|-----------|--------|------|
| **A2A ↔ MCP** | Agent identity ↔ Tool server identity | ✅ Production | [hybroai/a2a-adapter](https://github.com/hybroai/a2a-adapter) |
| **A2A ↔ ANP** | `a2a://` ↔ `anp://` resolution | 🧪 Experimental | [agent-name-protocol](https://github.com/agent-name-protocol) |
| **A2A ↔ ERC-8004** | Agent Card ↔ On-chain UAID | 🧪 Experimental | [EvoMap/gep-mcp-server](https://github.com/EvoMap/gep-mcp-server) |
| **A2A ↔ x402** | Agent identity ↔ Payment capability | ✅ Production | [switchboard](https://github.com/kcolbchain/switchboard) |

---

## 📋 Implementation Checklist for Agent Authors

- [ ] Publish `AgentCard` at `/.well-known/agent-card.json`
- [ ] Add `authentication` section with supported schemes
- [ ] Sign card with JWS (ES256 recommended)
- [ ] Publish DNS TXT `_a2a.domain` with card hash
- [ ] Register on GoDaddy ANS (`a2a://yourname`)
- [ ] Claim listing in A2A Registry
- [ ] Add `x402` / `AP2` if monetizing skills
- [ ] Implement OID4VP for JIT auth (optional)

---

## 📄 Contributing

Add identity/payment resources via PR with:
- Protocol category (DID / Auth / Payment / Verification)
- Specification link
- A2A integration pattern
- Production deployments