# AI Cloud Infrastructure Automation

Documentation, workflows, and technical reference architectures for using AI agents to configure, automate, and manage cloud infrastructure across DNS, hosting, networking, security, and deployment platforms.

## Overview

This repository captures reusable patterns and technical guidance for AI-assisted infrastructure engineering. The methodology is provider-agnostic: the same AI-driven approach works across different LLM providers (OpenAI, Anthropic, DeepSeek, etc.) and cloud platforms (Cloudflare, GitHub Pages, AWS, etc.).

## Repository Structure

```
.
├── README.md
├── CONTRIBUTING.md
├── docs/
│   ├── architecture/
│   │   └── reference-architecture.md
│   ├── providers/
│   │   ├── openai.md
│   │   ├── anthropic.md
│   │   └── deepseek.md
│   ├── platforms/
│   │   ├── cloudflare.md
│   │   ├── github-pages.md
│   │   └── github-actions.md
│   ├── workflows/
│   │   └── ai-assisted-cloud-configuration.md
│   └── case-studies/
│       ├── custom-domain-and-cloudflare-setup.md
│       └── cloudflare-github-pages-production-deployment.md
└── CONTRIBUTING.md
```

## Design Principles

- **Provider Interchangeability** — The AI provider is a configuration detail, not a dependency. Patterns and workflows are written to be portable across providers.
- **Reusable Knowledge Base** — Content is structured as an independent technical reference, not a project-specific log. Concepts are generalized and context is clearly explained.
- **Deployer-First** — Every workflow starts from a state where the AI agent has no pre-existing infrastructure knowledge. The agent discovers, validates, and acts using platform APIs.
- **Read-Only Discovery First** — Before proposing or applying changes, agents verify the current state through read-only platform APIs.

## Getting Started

1. Clone this repository.
2. Browse the [reference architecture](docs/architecture/reference-architecture.md) to understand the overall approach.
3. Select your AI provider from the [providers](docs/providers/) directory and your platform from the [platforms](docs/platforms/) directory.
4. Read the [AI-assisted cloud configuration workflow](docs/workflows/ai-assisted-cloud-configuration.md). Begin with read-only discovery and validation. Review proposed changes and obtain explicit approval before applying infrastructure changes. Do not provision resources or modify infrastructure during initial exploration.
5. For a working profile-routing example, see the [Hermes Agent multi-agent setup guide](docs/hermes-multi-agent-setup.md).

## License

MIT
