# DeepSeek

## Overview

DeepSeek provides high-performance models with strong reasoning capabilities. Models are available via the DeepSeek API and Azure AI Foundry.

## Recommended Models

| Model | Strengths | Use Case |
|-------|-----------|----------|
| DeepSeek-V4 | Latest, strongest reasoning | Complex infrastructure automation |
| DeepSeek-V3 | Fast, cost-effective | Routine tasks, status checks |
| DeepSeek-R1 | Deep reasoning, chain-of-thought | Architecture review, troubleshooting |

## Authentication

### Azure AI Foundry
```bash
export FOUNDRY_API_KEY="..."
export AZURE_FOUNDRY_ENDPOINT="https://<resource>.ai.azure.com"
```

### Direct API
```bash
export DEEPSEEK_API_KEY="sk-..."
```

## Operating Instructions Pattern

```markdown
Use the existing Azure Foundry DeepSeek deployment. Do not use or
configure the direct DeepSeek API. Preserve Azure configuration
and credentials.

Read-only discovery first: verify state through platform APIs before
proposing changes. Do not change production DNS, activate paid services,
or provision resources without explicit authorization.
```

## Tool Configuration

DeepSeek models support:
- **Function calling** — Tool use compatible with OpenAI-style function schemas
- **Structured reasoning** — Explicit reasoning blocks before tool calls
- **Code Mode execution** — Server-side code execution for automation scripts

## Best Practices

1. When using Azure AI Foundry, use the existing deployment — do not create new deployments or switch providers mid-session.
2. DeepSeek models benefit from explicit, structured operating instructions with clear authorization boundaries.
3. Leverage DeepSeek's strong reasoning for multi-step infrastructure validation — the model can independently verify changes against operating instructions before proposing them.
4. Keep operating instructions in version-controlled AGENTS.md files for reproducibility across sessions.
