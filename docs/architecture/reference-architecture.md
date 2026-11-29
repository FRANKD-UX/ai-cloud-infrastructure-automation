# Reference Architecture

## AI-Assisted Infrastructure Engineering

The core paradigm: an AI coding agent with access to platform APIs (via CLI, SDK, or MCP servers) acts as an infrastructure engineer. The agent works from explicit operating instructions (system prompts or AGENTS.md files) and uses read-only discovery before proposing or applying changes.

## Architecture Layers

```
┌─────────────────────────────────────────┐
│            Operating Instructions         │
│  (AGENTS.md, system prompts, rules)      │
├─────────────────────────────────────────┤
│              AI Provider                 │
│  (OpenAI, Anthropic, DeepSeek, etc.)     │
├─────────────────────────────────────────┤
│           Tool / MCP Layer               │
│  (CLI tools, API clients, MCP servers)   │
├─────────────────────────────────────────┤
│          Infrastructure APIs             │
│  (Cloudflare API, GitHub API, etc.)      │
├─────────────────────────────────────────┤
│        Cloud Infrastructure              │
│  (DNS, hosting, networking, security)    │
└─────────────────────────────────────────┘
```

## Key Design Decisions

### 1. Provider Interchangeability
The AI provider sits behind a well-defined tool interface. Switching providers requires only updating the operating instructions and authentication configuration — no workflow or infrastructure changes.

### 2. Read-Only Discovery
All infrastructure changes follow a discover → validate → propose → apply pattern. The agent first calls read-only API endpoints to understand current state, then validates against operating instructions, proposes changes for review, and only applies when authorized.

### 3. Stateless Sessions
Each AI session starts fresh. The agent discovers infrastructure state from APIs, not from persisted knowledge. This avoids drift between documentation and reality.

### 4. Human in the Loop
Changes to production DNS, paid services, or security policies require explicit authorization. The agent prepares changes locally for review before applying them.

## Session Lifecycle

1. **Bootstrap** — Load operating instructions and authenticate with platforms.
2. **Discovery** — Query platform APIs to understand current state.
3. **Validation** — Compare discovered state against intended configuration.
4. **Proposal** — Prepare changes as local files or diffs.
5. **Authorization** — Await explicit approval for production changes.
6. **Apply** — Execute approved changes and verify results.
