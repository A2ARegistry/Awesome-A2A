# 📖 Learning & Tutorials

> Official documentation, runnable code samples, architecture guides, and technical tutorials for building on the A2A protocol.

---

## 🎓 Official Learning Resources

| Resource | Publisher | Topics Covered | Link |
|---|---|---|---|
| **A2A Technical Documentation** | Google / A2A Project | Complete protocol spec: actors, transport, auth, Tasks, Messages, Artifacts, and Agent Cards | [a2aproject.github.io/A2A](https://a2aproject.github.io/A2A/#/documentation) |
| **Official Samples Repository** | A2A Project | Runnable multi-language clients, servers, and framework integrations in Python, TypeScript, Java, Go, and .NET | [github.com/a2aproject/a2a-samples](https://github.com/a2aproject/a2a-samples) |
| **A2A Protocol Announcement** | Google Developers Blog | Motivation, architecture overview, and initial launch partner ecosystem | [developers.googleblog.com](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/) |
| **Announcing ADK for Java 1.0.0** | Google Developers Blog | Building enterprise A2A agents with Java ADK, Google Maps grounding, and human-in-the-loop workflows | [developers.googleblog.com](https://developers.googleblog.com/en/announcing-adk-for-java-100-building-the-future-of-ai-agents-in-java/) |
| **Collaborative Agents Momentum** | Google Developers Blog | Real-world adoption, enterprise deployment patterns, and multi-agent coordination | [developers.googleblog.com](https://developers.googleblog.com/how-a2a-is-building-a-world-of-collaborative-agents/) |
| **A2A v1.0.0 Release Notes** | A2A Project | Stable milestone specification release notes, breaking changes, and conformance tests | [GitHub Release](https://github.com/a2aproject/A2A/releases/tag/v1.0.0) |

---

## 🏗️ Official Framework Samples & Code Labs

All samples below are directly runnable from the official [a2a-samples](https://github.com/a2aproject/a2a-samples) repository:

| Framework | Language | Demonstrated Concepts | Sample Code Link |
|---|---|---|---|
| **Hello World Scaffold** | Python | Minimal single-turn A2A agent server | [helloworld](https://github.com/a2aproject/a2a-samples/tree/main/samples/python/agents/helloworld) |
| **Google ADK** | Python | Multi-turn expense reimbursement agent with forms (`DataPart`) | [adk_expense_reimbursement](https://github.com/a2aproject/a2a-samples/tree/main/samples/python/agents/adk_expense_reimbursement) |
| **LangGraph** | Python | Multi-turn dialogue orchestration, real-time streaming, and tool execution | [langgraph](https://github.com/a2aproject/a2a-samples/tree/main/samples/python/agents/langgraph) |
| **CrewAI** | Python | Multi-role collaboration with file artifacts output | [crewai](https://github.com/a2aproject/a2a-samples/tree/main/samples/python/agents/crewai) |
| **Semantic Kernel** | Python | Semantic Kernel tool orchestration over A2A | [semantickernel](https://github.com/a2aproject/a2a-samples/tree/main/samples/python/agents/semantickernel) |
| **Genkit** | TypeScript | Movie recommendation conversational agent and client | [movie-agent](https://github.com/a2aproject/a2a-samples/tree/main/samples/js/src/agents/movie-agent) |
| **Spring Boot** | Java | Multi-transport agent (HTTP / gRPC) with OAuth2 security | [dice_agent_multi_transport](https://github.com/a2aproject/a2a-samples/tree/main/samples/java/agents/dice_agent_multi_transport) |
| **Semantic Kernel (.NET)** | C# / .NET | .NET AI tool integration and CLI host | [A2ASemanticKernelDemo](https://github.com/a2aproject/a2a-samples/tree/main/samples/dotnet/A2ASemanticKernelDemo) |
| **Go Reference Server** | Go | Complete A2A server and client implementation | [samples/go](https://github.com/a2aproject/a2a-samples/tree/main/samples/go) |

---

## 📚 Global A2A Registry Architecture & Migration Guides

| Guide | Description | Link |
|---|---|---|
| **A2A v1.0 Specification Guide** | Comprehensive breakdown of `supportedInterfaces[]`, `capabilities`, `skills[].tags`, and MIME mode conventions | [resources/spec](https://www.a2a-registry.org/resources/spec) |
| **Agent Card Migration (v0.3 ➔ v1.0)** | How to migrate legacy flat `url` and `inputSchema` cards to standard A2A v1.0 multi-interface manifests | [resources/a2a-guide](https://www.a2a-registry.org/resources/a2a-guide) |
| **Package Naming & Identity** | Reverse-DNS naming conventions (`com.company.agent`), domain binding, and collision prevention | [resources/guide/naming](https://www.a2a-registry.org/resources/guide/naming) |
| **Decentralized Discovery API** | How client agents invoke `POST /a2a/discover` to dynamically locate peer agents by task semantics | [resources/guide/api](https://www.a2a-registry.org/resources/guide/api) |
| **Agent Verification & Trust** | How DNS TXT challenge records (`_a2a.domain`) and GoDaddy ANS verify agent ownership | [resources/guide/visibility](https://www.a2a-registry.org/resources/guide/visibility) |
| **Registry Insights & Articles** | Deep-dives into agent-to-agent economics, micropayments, and decentralized orchestration | [resources/insights](https://www.a2a-registry.org/resources/insights) |

---

## 🛠️ Interactive Tool Tutorials

- **[Creating an Agent Card with Studio](https://www.a2a-registry.org/tools/builder)**: Use visual forms, AI generation, or import existing OpenAPI/MCP definitions.
- **[Diagnosing Manifest Errors with Validator](https://www.a2a-registry.org/tools/validator)**: Live testing against 4 tiers of validation with automatic error fixing.
- **[Hosting Your Agent Card](https://www.a2a-registry.org/tools/builder/hosting)**: Serving `/.well-known/agent-card.json` from Next.js, Cloudflare Workers, FastAPI, or Express.js.
