# GitHub Actions

## Overview

GitHub Actions is a CI/CD platform integrated with GitHub repositories. It runs workflows in response to events (push, pull request, schedule, manual dispatch) and is the primary automation engine for GitHub-based deployments.

## API Surfaces

| Interface | Description | Use Case |
|-----------|-------------|----------|
| GitHub REST API | Workflow management and dispatch | Programmatic triggering and status checks |
| GitHub CLI (`gh`) | Command-line workflow management | Local and CI automation |
| Workflow YAML | `.github/workflows/*.yml` | Declarative workflow definitions |

## Read-Only Discovery

```bash
# List workflow runs
gh run list --repo <owner>/<repo> --limit 10

# Check a specific workflow
gh workflow view <workflow-file> --repo <owner>/<repo>

# List repository secrets (names only, not values)
gh secret list --repo <owner>/<repo>
```

## Common Patterns

### Static Site Deployment to GitHub Pages
```yaml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pages: write
      id-token: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci && npm run build
      - uses: actions/configure-pages@v4
      - uses: actions/upload-pages-artifact@v3
      - uses: actions/deploy-pages@v4
```

### Worker Deployment to Cloudflare
```yaml
name: Deploy to Cloudflare Workers
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci && npm run build
      - uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

## Environment Variables and Secrets

| Variable | Context | Notes |
|----------|---------|-------|
| `secrets.*` | Repository or environment secrets | Encrypted, not visible in logs |
| `vars.*` | Repository configuration variables | Non-sensitive, visible in logs |
| `env.*` | Workflow-level environment | Defined in workflow YAML |
| `github.*` | Event and repository context | Automatic, includes `github.ref`, `github.sha`, etc. |

## Best Practices

1. Use OpenID Connect (OIDC) instead of long-lived API tokens when the platform supports it (e.g., `actions/deploy-pages@v4` for GitHub Pages, `cloudflare/wrangler-action@v3` for Cloudflare).
2. Scope `permissions` to the minimum required — don't use `write-all` by default.
3. Use `GITHUB_TOKEN` (automatic) instead of personal access tokens for GitHub API calls within workflows.
4. Cache dependencies (`actions/cache`, `actions/setup-node` cache) to reduce build times.
5. Run lint and typecheck steps before build to fail fast on code quality issues.
