# Anthropic

## Overview

Anthropic provides the Claude family of models via API and cloud platform integrations (AWS Bedrock, GCP Vertex AI). Claude models are known for strong instruction following, long context windows, and thoughtful reasoning.

## Recommended Models

| Model | Strengths | Use Case |
|-------|-----------|----------|
| Claude Sonnet 4 | Balanced speed and capability | General infrastructure tasks |
| Claude Opus 4 | Strongest reasoning, best for complex analysis | Architecture design, security audits |
| Claude Haiku 3.5 | Fast, cost-effective | Simple queries, status checks |

## Authentication

### Direct API
```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

### AWS Bedrock
```bash
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_REGION="us-east-1"
```

### GCP Vertex AI
```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account.json"
```

## Operating Instructions Pattern

```markdown
Use Claude via the Anthropic API. Preserve API configuration.

Prefer read-only discovery before proposing changes. Never commit
credentials or sensitive infrastructure details into documentation.
```

## Tool Configuration

Claude models support:
- **Tool use** — Structured tool definitions with JSON Schema
- **Parallel tool calls** — Multiple independent calls gated by `disable_parallel_tool_use`
- **Extended thinking** — Explicit reasoning tokens for complex multi-step tasks

## Best Practices

1. Leverage Claude's long context window (200K tokens) to include full platform API documentation in the system prompt.
2. Use extended thinking for complex infrastructure changes that require multi-step validation.
3. Prefer explicit, detailed tool descriptions — Claude uses tool descriptions for decision-making.
4. When using Bedrock or Vertex AI, ensure IAM roles have the minimum required permissions.
