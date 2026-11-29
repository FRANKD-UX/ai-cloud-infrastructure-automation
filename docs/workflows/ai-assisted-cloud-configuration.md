# AI-Assisted Cloud Configuration Workflow

## Objective

Use an AI coding agent to configure cloud infrastructure through platform APIs, following a structured discover → validate → propose → apply cycle with explicit human authorization gates.

## Prerequisites

- An AI coding agent harness with tool/MCP access (OpenCode, Claude Code, etc.)
- Platform API credentials or MCP OAuth connections
- Operating instructions (AGENTS.md or system prompt) defining scope and authorization boundaries
- A local working directory for preparing changes

## Workflow Steps

### 1. Bootstrap
Load operating instructions and authenticate with target platforms.

```
Load AGENTS.md → Authenticate → Verify connectivity (read-only call)
```

**Validation:** A successful read-only API call (e.g., list accounts, list zones) confirms connectivity. An MCP server connection or OAuth launch alone is not proof.

### 2. Discovery
Query platform APIs to understand current infrastructure state.

```
List zones/domains → List DNS records → List deployments → List security policies
```

**Key principle:** Discover from APIs, not from memory or assumptions. Infrastructure drifts; the API is the source of truth.

### 3. Validation
Compare discovered state against the intended configuration (from operating instructions or project requirements).

```
Discovered state vs. Intended state → Identify gaps → Flag conflicts
```

### 4. Proposal
Prepare changes as local files (configuration, deployment manifests, scripts) for human review.

```
Produce diffs → Write changes locally → Present for review
```

**Do not apply changes at this stage.** The proposal should be explicit about what will change and why.

### 5. Authorization
Await explicit human approval before applying changes to production.

```
"Ready to apply. The following changes: [list]. Proceed?" → Await "yes" or equivalent
```

**Production changes** (DNS records, paid services, security policies, new resource provisioning) require explicit authorization. Local-only or read-only operations do not.

### 6. Apply
Execute approved changes and verify results.

```
Apply changes → Verify (read current state) → Confirm alignment with intent
```

**Post-apply verification:** Re-run discovery queries to confirm the changes were applied correctly and no unintended side effects occurred.

## Example: Custom Domain Setup

### Context
A static site is deployed to GitHub Pages at `<owner>.github.io/<repo>`. The goal is to configure a custom domain (`example.com`) with Cloudflare DNS and GitHub Pages.

### Execution
1. **Bootstrap:** Authenticate with Cloudflare (MCP) and GitHub (CLI).
2. **Discovery:** List Cloudflare zones → find `example.com` → list DNS records. Check GitHub Pages config → note current `cname`.
3. **Validation:** DNS shows no `CNAME` pointing to `<owner>.github.io`. GitHub Pages has no custom domain set.
4. **Proposal:** Prepare:
   - Cloudflare: Add `CNAME` record `www.example.com → <owner>.github.io` (proxied)
   - GitHub Pages: Set `cname: www.example.com`, `https_enforced: true`
   - Operating instructions: Update `NEXT_PUBLIC_SITE_URL` if applicable
5. **Authorization:** Present the proposed changes. Wait for approval.
6. **Apply:** Create DNS record, update Pages config, verify with `dig` and `gh api`.

## Anti-Patterns

| Anti-Pattern | Why It Fails | Better Approach |
|--------------|-------------|-----------------|
| Skipping discovery | May overwrite existing records or miss conflicts | Always discover first |
| Applying without authorization | Production outages from untested changes | Gate on explicit approval |
| Hardcoding account IDs | Not portable across teams/projects | Discover from API |
| Assuming DNS propagation is instant | TTL delays cause intermittent failures | Verify and wait |
| Using one provider's pattern for another | API semantics differ | Follow platform-specific guides |

## Provider-Specific Considerations

- **OpenAI:** Use parallel function calls for discovery. Set `strict: true` for structured outputs.
- **Anthropic:** Use extended thinking for multi-step validation. Leverage 200K context for full API docs.
- **DeepSeek:** Keep operating instructions in AGENTS.md. Use explicit authorization boundaries in prompts.
