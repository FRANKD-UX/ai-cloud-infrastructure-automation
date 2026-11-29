# Contributing

Contributions of workflows, platform guides, provider configurations, and case studies are welcome.

## Guidelines

1. **Keep it reusable.** Write for a general audience, not for one specific project or account.
2. **No credentials.** Never include API keys, tokens, passwords, account IDs, or IP addresses. Use placeholders like `<your-account-id>`.
3. **Provider-agnostic where possible.** If content is specific to a provider or platform, place it in the appropriate directory and cross-reference from general documentation.
4. **Structured and consistent.** Follow the existing directory layout and document structure.
5. **Validate before submitting.** If your contribution includes a workflow, test it end-to-end with a new AI session before opening a pull request.

## Adding a New Provider

Create a new file under `docs/providers/` with:

- Supported models and their characteristics
- Authentication setup
- Any provider-specific quirks or best practices

## Adding a New Platform

Create a new file under `docs/platforms/` with:

- Platform overview and API surfaces
- Common infrastructure tasks (DNS, hosting, security, etc.)
- Read-only discovery commands
- Example AI agent directives

## Pull Request Process

1. Fork the repository.
2. Create a feature branch.
3. Add your content following the guidelines above.
4. Open a pull request with a clear description of the addition.
