# Case Study: Custom Domain and Cloudflare Setup

## Scenario

A static website is deployed to GitHub Pages at `<org>.github.io/<repo>`. The goal is to:

1. Move hosting to a custom domain (`<custom-domain>`).
2. Route traffic through Cloudflare for DNS, CDN, and DDoS protection.
3. Enforce HTTPS.
4. Maintain the existing CI/CD pipeline.

## Initial State

| Component | State |
|-----------|-------|
| GitHub Pages | Deployed at `<org>.github.io/<repo>` |
| Cloudflare | Zone exists, no DNS records for the subdomain |
| DNS | Custom domain registered elsewhere, nameservers pointed to Cloudflare |
| CI/CD | GitHub Actions builds and deploys static export to `gh-pages` branch |
| Framework | Next.js with static export, `basePath: "/<repo>"` |

## AI Agent Setup

### Operating Instructions
```markdown
Cloudflare MCP: https://mcp.cloudflare.com/mcp, server name cloudflare, OAuth.
Use the existing MCP connection for account discovery and read-only inventory.
Use existing project Wrangler configuration if present.

GitHub CLI available for repository management.

Do not change production DNS, activate paid services, or provision new
resources without explicit authorization. Prepare changes locally for review.

Reuse the existing deployment and identify the correct account/project through
read-only MCP calls before proposing changes.
```

### Provider Configuration
- Model: DeepSeek V4 Pro via Azure AI Foundry
- Tools: Cloudflare MCP server, GitHub CLI, shell access

## Execution Walkthrough

### Step 1: Bootstrap
- Agent loads AGENTS.md and platform skills.
- Authenticates with Cloudflare via OAuth MCP.
- Confirms GitHub CLI authentication.
- Verifies connectivity with read-only calls (list Cloudflare accounts, list GitHub repos).

### Step 2: Discovery
**Cloudflare:**
- Lists zones → finds the custom domain's zone.
- Lists DNS records → finds existing records (A, MX, TXT for email).
- Notes: A records point to current hosting, no CNAME for the subdomain.

**GitHub:**
- Checks Pages configuration → custom domain not set.
- Checks repository structure → Next.js project with `NEXT_PUBLIC_BASE_PATH="/<repo>"`.

### Step 3: Validation
- **Conflict identified:** Existing A records point to current hosting. Adding a CNAME for the same subdomain would conflict.
- **Decision needed:** Use a subdomain (e.g., `www`) or replace A records with Cloudflare proxied records.
- **Framework consideration:** `basePath` must change from `/<repo>` to empty string for root-hosted deployment.

### Step 4: Proposal
Agent prepares the following changes:

1. **Cloudflare DNS:**
   - Add `CNAME` record: `www.<custom-domain> → <org>.github.io` (proxied)
   - Preserve existing A records for apex domain
   - Add redirect rule: apex → `www`

2. **GitHub Pages:**
   - Set custom domain: `www.<custom-domain>`
   - Enable HTTPS enforcement

3. **Project Configuration:**
   - Update `NEXT_PUBLIC_BASE_PATH` to empty string (root deployment)
   - Update `NEXT_PUBLIC_SITE_URL` to `https://www.<custom-domain>`

All changes are prepared as local file diffs — nothing applied yet.

### Step 5: Authorization
Agent presents the proposal and awaits explicit approval. Human reviews:
- DNS changes don't conflict with email (MX preserved)
- Framework changes are correct for root deployment
- HTTPS enforcement will work with Cloudflare proxying

### Step 6: Apply
1. Update project configuration files locally.
2. Apply Cloudflare DNS changes via MCP.
3. Update GitHub Pages custom domain via API.
4. Wait for DNS propagation and HTTPS certificate provisioning.
5. Verify: `dig www.<custom-domain>` shows Cloudflare IPs, `curl -I https://www.<custom-domain>` returns 200.

## Post-Apply Verification

```bash
# Verify DNS
dig www.<custom-domain> +short
# → Cloudflare proxy IPs

# Verify HTTPS
curl -sI https://www.<custom-domain> | head -1
# → HTTP/2 200

# Verify Cloudflare proxy
curl -sI https://www.<custom-domain> | grep -i "cf-"
# → cf-ray, cf-cache-status headers present
```

## Lessons Learned

1. **Preserve existing records.** The domain had MX records for email — blindly clearing all records would break email delivery.
2. **Framework configuration matters.** Next.js `basePath` must match the deployment target. A project-site path on GitHub Pages doesn't work for custom domains without adjustment.
3. **Discovery catches drift.** The agent discovered A records pointing to an old host that the human had forgotten about. The proposal preserved what was needed and removed what wasn't.
4. **Provider is interchangeable.** The same workflow would work with OpenAI or Anthropic — only the authentication and tool calling syntax differs.
5. **MCP simplifies discovery.** The Cloudflare MCP server provided structured tools rather than raw API calls, reducing the chance of query errors.
