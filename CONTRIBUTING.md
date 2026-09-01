# Contributing to Awesome A2A Verified

Thank you for helping curate the **verification-gated** A2A resource list! This document outlines the inclusion criteria, submission process, and category-specific templates.

---

## 🎯 Inclusion Criteria (Mandatory)

Every entry must satisfy **ALL** of the following:

| Requirement | Verification Method |
|-------------|---------------------|
| **Live Agent Card** | Accessible at `https://domain/.well-known/agent-card.json` |
| **Schema Valid** | Passes [A2A Validator](https://www.a2a-registry.org/tools/validator) (Tier 1: Schema) |
| **Active Maintenance** | Commit/release within last 90 days |
| **Verification** | At least one: ✅ DNS / ✅ ANS / ✅ GitHub / ✅ Claimed |
| **Production-Ready** | Not a toy/demo; real users or documented deployment |

> **Unclaimed but valid** entries (⚠️) are listed in category files but **excluded from promoted sections** in README.

---

## 📋 Submission Process

1. **Fork** this repository
2. **Run validation** on your candidate:
   ```bash
   npx @a2a-validate/validate https://your-domain/.well-known/agent-card.json
   ```
3. **Add entry** to the appropriate category file using the template below
4. **Open PR** with:
   - Category file modified
   - Verification method used
   - Link to live Agent Card
   - Brief description of what the agent/tool does

---

## 📝 Category-Specific Templates

### 🤖 Agents (`AGENTS.md`)

```markdown
| **Agent Name** | ✅ DNS | Skill 1, Skill 2, Skill 3 | [Card](https://domain/.well-known/agent-card.json) | [Registry](https://a2a-registry.org/agent/pkg.name) |
```

**Required fields:**
- Verification badge (DNS/ANS/GitHub/Claimed)
- 2-3 key skills (comma-separated)
- Direct link to Agent Card
- Registry link (if listed; otherwise "—")

### 🏗️ Frameworks (`FRAMEWORKS.md`)

```markdown
| **Framework Name** | Language | A2A Support | Registry | Stars | Notes |
|--------------------|----------|-------------|----------|-------|-------|
```

**Required fields:**
- Language(s)
- A2A support type (Native / Wrapper / Plugin)
- Registry link or "—"
- GitHub stars (approx)
- One-line differentiator

### 🛠️ Tools (`TOOLS.md`)

```markdown
| **Tool Name** | Purpose | Language | Install | Link |
|---------------|---------|----------|---------|------|
```

**Required fields:**
- Category (SDK / CLI / Generator / Hosting / Utility)
- Primary language
- Install command (npm/pip/cargo/go get)
- Repo or registry link

### 🔐 Identity/Auth/Payments (`IDENTITY.md`)

```markdown
| **Solution** | Method | Purpose | Repo |
|--------------|--------|---------|------|
```

**Required fields:**
- Standard/protocol name
- Auth method (DID / OAuth / API Key / ZK / etc.)
- One-line purpose
- Spec or repo link

### 📦 Registries (`REGISTRIES.md`)

```markdown
| **Registry** | Scope | Verification | Discovery Method | Link |
|--------------|-------|--------------|------------------|------|
```

**Required fields:**
- Registry name
- Scope (Global / Marketplace / Enterprise / Search)
- Verification method
- Discovery protocol support
- Link

### 📖 Learning (`LEARNING.md`)

```markdown
| **Resource** | Format | Level | Duration | Link |
|--------------|--------|-------|----------|------|
```

**Required fields:**
- Title
- Format (Article / Video / Course / Lab / Cheatsheet)
- Target level (Beginner / Intermediate / Advanced)
- Time to complete
- Direct link

### 🌐 Ecosystem (`ECOSYSTEM.md`)

```markdown
| **Bridge/Gateway/Platform** | Protocols | Purpose | Repo |
|-----------------------------|-----------|---------|------|
```

**Required fields:**
- Integration type (Bridge / Gateway / Platform / Standard)
- Protocols connected
- One-line purpose
- Repo or spec link

---

## ✅ Verification Checklist (Run Before PR)

- [ ] Agent Card returns HTTP 200
- [ ] `Content-Type: application/a2a+json` or `application/json`
- [ ] JSON validates against A2A v1.0 schema
- [ ] Required fields present: `name`, `description`, `version`, `package_name`, `supportedInterfaces`, `capabilities`, `skills`
- [ ] `skills[].tags` present (required in v1.0)
- [ ] `supportedInterfaces[].protocolBinding` valid
- [ ] DNS TXT `_a2a.domain` exists (if claiming DNS)
- [ ] ANS resolves (if claiming ANS)
- [ ] GitHub org owns repo with card (if claiming GitHub)
- [ ] Last commit < 90 days ago
- [ ] Runs through [Validator](https://www.a2a-registry.org/tools/validator) with **0 errors**

---

## 🚫 Common Rejection Reasons

| Reason | Fix |
|--------|-----|
| Agent Card returns 404/500 | Fix hosting / deployment |
| `Content-Type` not JSON | Add proper header |
| Schema validation errors | Fix missing/invalid fields |
| v0.3 format detected (`url`, `inputSchema`) | Migrate to v1.0 (`supportedInterfaces`, `skills[].tags`) |
| No verification method | Add DNS TXT, ANS, or claim in registry |
| Stale (no commits > 90 days) | Show active maintenance |
| Demo/toy only | Document production deployment |

---

## 🏷️ Badge Reference

| Badge | Markdown | Meaning |
|-------|----------|---------|
| ✅ DNS | `✅ DNS` | Domain ownership via DNS TXT |
| ✅ ANS | `✅ ANS` | GoDaddy ANS verified |
| ✅ GitHub | `✅ GitHub` | GitHub org ownership |
| ✅ Claimed | `✅ Claimed` | Owner claimed in registry |
| ⚠️ Unclaimed | `⚠️ Unclaimed` | Valid card, no owner auth |
| 🧪 Experimental | `🧪 Experimental` | Not yet stable |
| ☁️ Cloud | `☁️ Cloud` | Hosted service only |

---

## 📞 Questions?

- Open a [Discussion](https://github.com/A2ARegistry/Awesome-A2A/discussions)
- Join [A2A Registry Discord](https://discord.gg/a2a-registry)
- Email: `curators@a2a-registry.org`

---

*Maintained by the [A2A Registry](https://a2a-registry.org) team.*