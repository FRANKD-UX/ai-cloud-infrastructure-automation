# OpenAI

## Overview

OpenAI provides the GPT family of models via API, Azure OpenAI Service, and the ChatGPT platform. This guide covers configuration for AI-assisted infrastructure engineering with OpenAI models.

## Recommended Models

| Model | Strengths | Use Case |
|-------|-----------|----------|
| GPT-4o | Fast, cost-effective, strong reasoning | General infrastructure tasks |
| GPT-4.1 | Improved coding and instruction following | Complex automation workflows |
| o3 / o4-mini | Deep reasoning with chain-of-thought | Architecture design, security review |

## Authentication

### Direct API
```bash
export OPENAI_API_KEY="sk-..."
```

### Azure OpenAI Service
```bash
export AZURE_OPENAI_API_KEY="..."
export AZURE_OPENAI_ENDPOINT="https://<resource>.openai.azure.com"
export AZURE_OPENAI_DEPLOYMENT="gpt-4o"
```

## Operating Instructions Pattern

```markdown
Use the existing Azure OpenAI deployment. Preserve Azure configuration.
Do not configure direct OpenAI API access.

Read-only discovery first: verify state through platform APIs before
proposing changes. Do not change production DNS, activate paid services,
or provision resources without explicit authorization.
```

## Tool Configuration

OpenAI models support:
- **Function calling** — Native tool use with structured JSON schemas
- **Parallel tool calls** — Multiple independent calls in a single turn
- **Structured outputs** — Guaranteed JSON responses matching a schema

For platforms with MCP (Model Context Protocol) servers, configure the MCP connection in the agent harness rather than defining tools inline.

## Best Practices

1. Use `response_format` for structured data extraction from platform APIs.
2. Prefer parallel tool calls for independent discovery queries.
3. Set explicit `instructions` / system prompts with platform-specific guidance.
4. Use Azure OpenAI Service for enterprise deployments with existing Azure infrastructure.
