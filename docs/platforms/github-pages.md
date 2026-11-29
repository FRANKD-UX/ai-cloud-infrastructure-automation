# GitHub Pages

## Overview

GitHub Pages provides static site hosting directly from a GitHub repository. It supports custom domains, HTTPS enforcement, and build workflows through GitHub Actions.

## API Surfaces

| Interface | Description | Use Case |
|-----------|-------------|----------|
| GitHub REST API | Repository and Pages management | Programmatic configuration |
| GitHub CLI (`gh`) | Command-line interface | Local and CI automation |
| Repository Settings | Web UI at `github.com/<owner>/<repo>/settings/pages` | Manual verification |

## Read-Only Discovery

```bash
# Check Pages configuration
gh api repos/<owner>/<repo>/pages

# Check custom domain
gh api repos/<owner>/<repo>/pages --jq '.cname'

# List repository environments
gh api repos/<owner>/<repo>/environments
```

## Common Tasks

### Enable GitHub Pages
```bash
gh api repos/<owner>/<repo>/pages \
  --method POST \
  -f "source[branch]=main" \
  -f "source[path]=/"
```

### Configure Custom Domain
```bash
gh api repos/<owner>/<repo>/pages \
  --method PUT \
  -f "cname=example.com" \
  -f "https_enforced=true"
```

### Deploy Static Site
- Push to the configured branch (commonly `main`, `gh-pages`, or `master`)
- Or use GitHub Actions with `actions/deploy-pages`

## Framework Considerations

| Framework | Export Target | Notes |
|-----------|--------------|-------|
| Next.js | Static export (`output: 'export'`) | Set `basePath` for project sites, omit for user/org sites |
| Astro | Static by default | Works out of the box |
| Hugo | Static by design | Native support |
| Jekyll | Static by design | GitHub's native Pages processor |

## Operating Instructions Pattern

```markdown
Preserve the existing GitHub Pages workflow. Do not change the deployment
branch or CI pipeline without explicit authorization.

Verify Pages configuration through the GitHub API before proposing changes.
Never commit credentials or API tokens to the repository.
```

## Best Practices

1. Use a dedicated GitHub Actions workflow for Pages deployment rather than the built-in branch-based deployment for more control.
2. Store the custom domain as a `CNAME` file in the repository root or use the API — both produce the same result.
3. When switching from a project site (`/<repo>`) to a user/org site (root), update `basePath` or equivalent configuration and DNS records simultaneously.
4. GitHub Pages enforces HTTPS automatically for `github.io` domains; for custom domains, set `https_enforced: true`.
