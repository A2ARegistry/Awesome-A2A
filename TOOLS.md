# 🛠️ Developer Tools & SDKs

> Complete catalog of official SDKs, community client/server libraries, validators, and CLI utilities for the A2A protocol.

---

## 📦 Official A2A SDKs

Maintained under the official [a2aproject](https://github.com/a2aproject) organization:

| SDK | Language | Repository | Package Name | Status |
|---|---|---|---|---|
| **a2a-python** | Python | [a2aproject/a2a-python](https://github.com/a2aproject/a2a-python) | `a2a-python` (PyPI) | ✅ Official v1.0 |
| **a2a-js** | JavaScript / TypeScript | [a2aproject/a2a-js](https://github.com/a2aproject/a2a-js) | `@a2a-js/sdk` (npm) | ✅ Official v1.0 |
| **a2a-go** | Go | [a2aproject/a2a-go](https://github.com/a2aproject/a2a-go) | `github.com/a2aproject/a2a-go` | ✅ Official v1.0 |
| **a2a-rs** | Rust | [a2aproject/a2a-rs](https://github.com/a2aproject/a2a-rs) | `a2a-protocol` (crates.io) | ✅ Official v1.0 |
| **a2a-dotnet** | C# / .NET | [a2aproject/a2a-dotnet](https://github.com/a2aproject/a2a-dotnet) | `A2A.Protocol` (NuGet) | ✅ Official v1.0 |

---

## 🛠️ Global A2A Registry Developer Tools

Free developer tools provided by the [Global A2A Registry](https://www.a2a-registry.org):

| Tool | Purpose | Description | Link |
|---|---|---|---|
| **A2A Card Builder & Studio** | Visual Authoring | Interactive visual form builder, bi-directional JSON editor, AI draft generator, OpenAPI & MCP import converters | [tools/builder](https://www.a2a-registry.org/tools/builder) |
| **A2A 4-Tier Validator** | Conformance Testing | Validates against A2A v1.0 schema, checks CORS/MIME headers, scores natural language search prompts, and validates JWS signatures & DNS TXT | [tools/validator](https://www.a2a-registry.org/tools/validator) |
| **Agent Deployment Snippet Generator** | Code Scaffolding | Ready-to-copy route handlers serving `/.well-known/agent-card.json` for Next.js, Cloudflare Workers, FastAPI, Express, and Nginx | [tools/builder](https://www.a2a-registry.org/tools/builder) |
| **Agent Registration & Verification** | Global Indexing | Real-time URL validation and DNS `_a2a.domain` cryptographic challenge verification for global discovery | [submit](https://www.a2a-registry.org/submit) |
| **Multi-Agent Playground** | Orchestration Sandbox | Test live discovery, message routing, and multi-turn agent conversations | [playground](https://www.a2a-registry.org/playground) |

---

## 🧰 Community SDKs & Libraries by Language

### 🐍 Python
- **[a2a-adapter](https://github.com/hybroai/a2a-adapter)** by `@hybroai` — Converts agents built with n8n, LangGraph, CrewAI, LangChain, Claude Code, Codex, or Ollama into A2A-compatible servers with auto-generated Agent Cards. (PyPI: `a2a-adapter`)
- **[distributed-a2a](https://github.com/Barra-Technologies/distributed_a2a)** by `@Barra-Technologies` — Library for building and orchestrating A2A agents with registry service, routing client, and MCP management. (PyPI: `distributed-a2a`)
- **[fasta2a](https://github.com/datalayer/fasta2a)** by `@datalayer` — Framework-agnostic ASGI server library for exposing agents via A2A with pluggable storage and broker backends.
- **[a2a_min](https://github.com/pacingola/a2a_min)** by `@pacingola` — Minimalistic Python SDK for lightweight A2A client and server communication.
- **[python-a2a](https://github.com/themanojdesai/python-a2a)** by `@themanojdesai` — Easy-to-use Python library for implementing the A2A protocol.
- **[legion-a2a](https://github.com/TheRaLabs/legion-a2a)** by `@TheRaLabs` — Type-safe Python implementation featuring both Pydantic v2 and dataclass models.
- **[A2AServer](https://github.com/johnson7788/A2AServer)** by `@johnson7788` — Python server implementation of A2A with built-in MCP tool integration.
- **[Bindu](https://github.com/getbindu/Bindu)** by `@getbindu` — Production agent runtime wrapping LangChain, CrewAI, or Agno with `bindufy()` to add A2A, DID identity, OAuth2, and x402 payments.

### 🦀 Rust
- **[ra2a](https://github.com/qntx/ra2a)** by `@qntx` — Comprehensive Rust SDK for A2A v1.0 supporting all 12 JSON-RPC methods, gRPC/SSE streaming, Axum handlers, and PostgreSQL/MySQL/SQLite persistence.
- **[jamjet-a2a](https://github.com/jamjet-labs/jamjet-a2a)** by `@jamjet-labs` — Standalone TCK-conformant Rust SDK for A2A v1.0 with coordinator routing and MCP bridge.
- **[a2a-rust](https://github.com/tomtom215/a2a-rust)** by `@tomtom215` — Quad-transport (JSON-RPC/REST/WebSocket/gRPC) SDK with JWS ES256 card signing. (crates.io: `a2a-protocol-sdk`)
- **[turul-a2a](https://github.com/aussierobots/turul-a2a)** by `@aussierobots` — Proto-first Rust SDK with AWS Lambda, SQLite, PostgreSQL, and DynamoDB storage backends.
- **[awaken](https://github.com/awakenworks/awaken)** by `@awakenworks` — Agent runtime serving AI SDK, CopilotKit, A2A, and MCP concurrently from one backend.
- **[a2a-rs (EmilLindfors)](https://github.com/EmilLindfors/a2a-rs)** by `@EmilLindfors` — Idiomatic Rust implementation following hexagonal architecture with HTTP and WebSocket transports.

### 🐹 Go
- **[trpc-a2a-go](https://github.com/trpc-group/trpc-a2a-go)** by `@trpc-group` — Production Go implementation by Tencent tRPC team with streaming responses, session management, and JWT/OAuth2 auth.
- **[a2a-go (yeeaiclub)](https://github.com/yeeaiclub/a2a-go)** by `@yeeaiclub` — Full protocol implementation in Go with middleware and auth support.
- **[agent-sdk-go](https://github.com/agenticenv/agent-sdk-go)** by `@agenticenv` — Production-grade Go SDK for durable AI agents built on Temporal workflows with first-class A2A support.
- **[a2a-go (a2aserver)](https://github.com/a2aserver/a2a-go)** by `@a2aserver` — Go library for implementing A2A server endpoints.

### 📇 JavaScript / TypeScript
- **[a2a-ai-provider](https://github.com/DracoBlue/a2a-ai-provider)** by `@DracoBlue` — Community A2A provider for the Vercel AI SDK (`generateText`, `streamText`).
- **[artinet-sdk](https://github.com/the-artinet-project/artinet-sdk)** by `@the-artinet-project` — TypeScript A2A server/client SDK focused on production reliability and DX.
- **[nestjs-a2a](https://github.com/thestupd/nestjs-a2a)** by `@thestupd` — Module for integrating A2A protocol into NestJS enterprise backends.
- **[ucp-js-sdk](https://github.com/OmnixHQ/ucp-js-sdk)** by `@OmnixHQ` — Runtime-validated Zod schemas and TypeScript types for Universal Commerce Protocol with A2A transport bindings. (npm: `@omnixhq/ucp-js-sdk`)

### 💎 Ruby
- **[agent2agent](https://github.com/general-intelligence-systems/agent2agent)** by `@general-intelligence-systems` — Full-featured Ruby SDK built on Falcon + Async for fiber-based concurrency with JSON-RPC and REST bindings. (RubyGems: `agent2agent`)
- **[a2a (Ruby)](https://github.com/wilsonsilva/a2a)** by `@wilsonsilva` — Ruby gem providing A2A data structures, validation, and serialization. (RubyGems: `a2a`)
- **[llm.rb](https://github.com/llmrb/llm.rb)** by `@llmrb` — AI runtime with `LLM::A2A` letting agents consume remote A2A skills as local tools.

### 🔷 C# / .NET
- **[a2a-net](https://github.com/neuroglia-io/a2a-net)** by `@neuroglia-io` — .NET implementation for interoperable agent communication across enterprise frameworks.
- **[a2adotnet](https://github.com/azixaka/a2adotnet)** by `@azixaka` — C# / .NET implementation of the A2A protocol.

### ⚡ C++ & Other Languages
- **[a2a-cpp](https://github.com/MisterVVP/a2a-cpp)** by `@MisterVVP` — C++20 SDK with discovery, REST/JSON-RPC/gRPC transports, streaming, and CMake/vcpkg support.
- **[agent-protocol](https://github.com/openJiuwen-ai/agent-protocol)** by `@openJiuwen-ai` — C++ SDK for Agent2Agent (A2A) and MCP protocols.
- **[mcp-lisp](https://github.com/jsulmont/mcp-lisp)** by `@jsulmont` — Common Lisp SDK for MCP and A2A with REPL agent and multi-provider LLM support.

---

## 🔧 CLI & Runtime Tools

| Tool | Language | Description | Link |
|---|---|---|---|
| **a2a-cli** | Go | Official command-line client for discovering, querying, and invoking A2A agents | [a2aproject/a2a-go](https://github.com/a2aproject/a2a-go) |
| **ah-cli** | TypeScript | Local daemon running Claude/Codex agents and exposing them over A2A v1.0 | [annals-ai/ah-cli](https://github.com/annals-ai/ah-cli) |
| **Inference Gateway CLI** | Go | CLI routing agentic AI requests with native A2A protocol support | [inference-gateway/cli](https://github.com/inference-gateway/cli) |
| **Clayborn** | Node.js | Zero-dependency runtime hosting personal agents behind NAT onto A2A network | [nvwalj/clayborn](https://github.com/nvwalj/clayborn) |
