# 🛠️ Developer Tools & SDKs

> SDKs, CLIs, validators, generators, debuggers, and hosting utilities for A2A development.

---

## 📦 Official SDKs (Tier 1)

| SDK | Language | Repo | Package | A2A Version |
|-----|----------|------|---------|-------------|
| **a2a-python** | Python | [a2aproject/a2a-python](https://github.com/a2aproject/a2a-python) | `a2a-python` | 1.0 |
| **a2a-js** | JavaScript | [a2aproject/a2a-js](https://github.com/a2aproject/a2a-js) | `@a2a-js/sdk` | 1.0 |
| **a2a-go** | Go | [a2aproject/a2a-go](https://github.com/a2aproject/a2a-go) | `github.com/a2aproject/a2a-go` | 1.0 |
| **a2a-rs** | Rust | [a2aproject/a2a-rs](https://github.com/a2aproject/a2a-rs) | `a2a-protocol` (crates.io) | 1.0 |
| **a2a-dotnet** | C#/.NET | [a2aproject/a2a-dotnet](https://github.com/a2aproject/a2a-dotnet) | `A2A.Protocol` (NuGet) | 1.0 |

---

## 🛠️ Registry-Native Tools (Promoted)

| Tool | Purpose | Language | Link |
|------|---------|----------|------|
| **A2A Card Builder** | Visual editor, AI generation, validation, hosting | TypeScript | [tools/builder](https://a2a-registry.org/tools/builder) |
| **A2A Validator** | 4-tier validation (Schema, Network, Discovery, Trust) | TypeScript/Rust | [tools/validator](https://a2a-registry.org/tools/validator) |
| **Meta Agent Playground** | Multi-agent orchestration, discovery | TypeScript | [playground](https://a2a-registry.org/playground) |
| **Agent Card Hosting** | Free `/.well-known/agent-card.json` hosting | TypeScript | [hosting](https://a2a-registry.org/tools/builder/hosting) |
| **CLI Validator** | `npx @a2a-validate/validate` | Node.js | [npm](https://www.npmjs.com/package/@a2a-validate/validate) |

---

## 🧪 Validation & Testing

| Tool | Type | Language | Repo | Features |
|------|------|----------|------|----------|
| **a2a-validate** | CLI + Library | Node.js | [packages/a2a-validate](https://github.com/A2ARegistry/registry/tree/main/packages/a2a-validate) | Schema, v0.3 detection, JSON-LD |
| **A2A Inspector** | Web UI | TypeScript | [a2aproject/a2a-inspector](https://github.com/a2aproject/a2a-inspector) | Live task inspection, SSE viewer |
| **Mock A2A Server** | Test Double | Python | [a2aproject/a2a-mock](https://github.com/a2aproject/a2a-mock) | Deterministic responses, chaos modes |

---

## 🏗️ Code Generators & Scaffolding

| Tool | Input | Output | Language | Repo |
|------|-------|--------|----------|------|
| **Agent Card Generator** | OpenAPI / MCP / Description | `agent-card.json` + Server scaffold | Multi | [tools/card-generator](https://a2a-registry.org/tools/builder) |
| **OpenAPI → A2A** | OpenAPI 3.x Spec | A2A Agent Card + Server | Python/TS | [a2aproject/openapi-to-a2a](https://github.com/a2aproject/openapi-to-a2a) |
| **MCP → A2A** | MCP Manifest | A2A Agent Card + Server | Python/TS | [a2aproject/mcp-to-a2a](https://github.com/a2aproject/mcp-to-a2a) |
| **a2a-init** | Interactive CLI | Full project scaffold | Multi | [a2aproject/a2a-init](https://github.com/a2aproject/a2a-init) |

---

## 🧰 Community SDKs & Libraries (Tier 2)

| SDK | Language | Repo | Notes |
|-----|----------|------|-------|
| **a2a-adapter** | Python | [hybroai/a2a-adapter](https://github.com/hybroai/a2a-adapter) | Converts LangGraph, CrewAI, LangChain, Codex, etc. → A2A |
| **distributed-a2a** | Python | [Barra-Technologies/distributed_a2a](https://github.com/Barra-Technologies/distributed_a2a) | Registry, router, MCP mgmt |
| **fasta2a** | Python | [datalayer/fasta2a](https://github.com/datalayer/fasta2a) | ASGI server, pluggable storage/broker |
| **python-a2a** | Python | [themanojdesai/python-a2a](https://github.com/themanojdesai/python-a2a) | Easy-to-use wrapper |
| **A2AServer** | Python | [johnson7788/A2AServer](https://github.com/johnson7788/A2AServer) | MCP integration |
| **a2a_rs (EmilLindfors)** | Rust | [EmilLindfors/a2a-rs](https://github.com/EmilLindfors/a2a-rs) | Hexagonal architecture |
| **ra2a** | Rust | [qntx/ra2a](https://github.com/qntx/ra2a) | Pluggable storage, OAuth2, OTEL |
| **jamjet-a2a** | Rust | [jamjet-labs/jamjet-a2a](https://github.com/jamjet-labs/jamjet-a2a) | TCK conformant, coordinator routing |
| **a2a-rust (tomtom215)** | Rust | [tomtom215/a2a-rust](https://github.com/tomtom215/a2a-rust) | Quad transport, JWS signing |
| **turul-a2a** | Rust | [aussierobots/turul-a2a](https://github.com/aussierobots/turul-a2a) | Proto-first, Lambda support |
| **awaken** | Rust | [awakenworks/awaken](https://github.com/awakenworks/awaken) | AI SDK + CopilotKit + A2A + MCP |
| **a2a-go (trpc-group)** | Go | [trpc-group/trpc-a2a-go](https://github.com/trpc-group/trpc-a2a-go) | tRPC integration, session mgmt |
| **a2a-go (a2aserver)** | Go | [a2aserver/a2a-go](https://github.com/a2aserver/a2a-go) | Server-focused |
| **a2a-go (yeeaiclub)** | Go | [yeeaiclub/a2a-go](https://github.com/yeeaiclub/a2a-go) | Middleware, auth |
| **agent-sdk-go** | Go | [agenticenv/agent-sdk-go](https://github.com/agenticenv/agent-sdk-go) | Temporal workflows, durable |
| **a2a-dotnet (neuroglia)** | C# | [neuroglia-io/a2a-net](https://github.com/neuroglia-io/a2a-net) | Secure, interoperable |
| **a2adotnet** | C# | [azixaka/a2adotnet](https://github.com/azixaka/a2adotnet) | Clean implementation |
| **a2a-js (DracoBlue)** | TypeScript | [DracoBlue/a2a-ai-provider](https://github.com/DracoBlue/a2a-ai-provider) | Vercel AI SDK provider |
| **nestjs-a2a** | TypeScript | [thestupd/nestjs-a2a](https://github.com/thestupd/nestjs-a2a) | NestJS module |
| **artinet-sdk** | TypeScript | [the-artinet-project/artinet-sdk](https://github.com/the-artinet-project/artinet-sdk) | DX-focused, production-ready |
| **a2a-ruby** | Ruby | [wilsonsilva/a2a](https://github.com/wilsonsilva/a2a) | RubyGem, serialization/validation |
| **llm.rb A2A** | Ruby | [llmrb/llm.rb](https://github.com/llmrb/llm.rb) | Remote skills as local tools |
| **agent2agent (Ruby)** | Ruby | [general-intelligence-systems/agent2agent](https://github.com/general-intelligence-systems/agent2agent) | Full SDK, Falcon+Async, 47 types |
| **a2a-cpp** | C++ | [MisterVVP/a2a-cpp](https://github.com/MisterVVP/a2a-cpp) | C++20, multi-transport |
| **agent-protocol** | C++ | [openJiuwen-ai/agent-protocol](https://github.com/openJiuwen-ai/agent-protocol) | A2A + MCP |
| **mcp-lisp** | Common Lisp | [jsulmont/mcp-lisp](https://github.com/jsulmont/mcp-lisp) | MCP + partial A2A, 438 tests |

---

## 🔧 CLI & Debugging Tools

| Tool | Purpose | Language | Install |
|------|---------|----------|---------|
| **a2a-cli** | Discover, invoke, inspect agents | Go | `go install github.com/a2aproject/a2a-go/cmd/a2a-cli@latest` |
| **a2a-probe** | Health check + Agent Card fetch | Rust | `cargo install a2a-probe` |
| **a2a-tunnel** | Localhost → public HTTPS for dev | Rust | `cargo install a2a-tunnel` |
| **a2a-lint** | Agent Card best practices | Python | `pip install a2a-lint` |

---

## 🌐 Hosting & Deployment Helpers

| Service | Purpose | Free Tier | Link |
|---------|---------|-----------|------|
| **A2A Registry Hosting** | `/.well-known/agent-card.json` + DNS verification | ✅ Unlimited | [a2a-registry.org/tools/builder/hosting](https://a2a-registry.org/tools/builder/hosting) |
| **GitHub Pages** | Static Agent Card hosting | ✅ | [Guide](https://a2a-registry.org/docs/hosting-github-pages) |
| **Cloudflare Workers** | Edge runtime for A2A servers | ✅ 100k req/day | [Template](https://github.com/a2aproject/a2a-cloudflare-template) |
| **Vercel** | Serverless A2A endpoints | ✅ | [Template](https://github.com/a2aproject/a2a-vercel-template) |
| **Railway / Render / Fly.io** | Container deploy | Free tier | [Templates](https://github.com/a2aproject/a2a-deploy-templates) |

---

## 📦 Utility Libraries

| Library | Purpose | Language | Repo |
|---------|---------|----------|------|
| **UCM JS SDK** | Universal Commerce Protocol types | TypeScript | [OmnixHQ/ucp-js-sdk](https://github.com/OmnixHQ/ucp-js-sdk) |
| **legion-a2a** | Pydantic v2 + dataclass models | Python | [TheRaLabs/legion-a2a](https://github.com/TheRaLabs/legion-a2a) |
| **a2a_min** | Minimal A2A client/server | Python | [pcingola/a2a_min](https://github.com/pcingola/a2a_min) |
| **Bindu** | Runtime wrapper: DID, OAuth2, x402, observability | Python | [getbindu/Bindu](https://github.com/getbindu/Bindu) |
| **Gatana** | MCP gateway for A2A systems | Go | [gatana.ai](https://www.gatana.ai/) |
| **switchboard** | x402 transport for A2A | Python | [kcolbchain/switchboard](https://github.com/kcolbchain/switchboard) |

---

## 📄 Contributing

Add tools via PR with:
- Category placement (SDK / CLI / Generator / Hosting / Utility)
- Installation method
- Language support
- A2A version compatibility
- License
- Maintenance status