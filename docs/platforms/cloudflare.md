# Cloudflare

## Overview

Cloudflare provides DNS, CDN, DDoS protection, Workers (serverless compute), Durable Objects, R2 (object storage), D1 (SQLite), KV, and Zero Trust networking. Its comprehensive API and MCP (Model Context Protocol) server make it well-suited for AI-assisted infrastructure management.

## API Surfaces

| Interface | Description | Use Case |
|-----------|-------------|----------|
| REST API | Full-featured HTTP API | Programmatic infrastructure management |
| MCP Server | Model Context Protocol server at `https://mcp.cloudflare.com/mcp` | AI agent tool access |
| Wrangler CLI | Local dev and deployment for Workers | Project-level operations |
| cf CLI | Cloudflare's official CLI (beta) | Cross-product resource management |
| Dashboard | Web UI at `dash.cloudflare.com` | Manual verification |

## Read-Only Discovery

Before proposing changes, verify current state:

```bash
# List zones (domains)
curl -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  https://api.cloudflare.com/client/v4/zones

# List DNS records for a zone
curl -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  https://api.cloudflare.com/client/v4/zones/<zone-id>/dns_records

# List Workers
curl -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  https://api.cloudflare.com/client/v4/accounts/<account-id>/workers/scripts
```

With MCP, the agent calls these endpoints through structured tools without managing HTTP directly.

## Common Tasks

### DNS Management
- Add/update/delete DNS records (A, AAAA, CNAME, TXT, MX)
- DNSSEC configuration
- Nameserver delegation

### Workers Deployment
- Deploy serverless functions via Wrangler or API
- Configure bindings (KV, R2, D1, Durable Objects, Secrets)
- Set up custom domains and routes

### Security
- WAF rules and rate limiting
- Bot management (Turnstile)
- Zero Trust Access policies
- SSL/TLS configuration

### Storage
- R2 buckets for object storage
- D1 databases for relational data
- KV for key-value storage

## MCP Configuration

Add to your agent's MCP configuration:

```json
{
  "mcpServers": {
    "cloudflare": {
      "type": "oauth",
      "url": "https://mcp.cloudflare.com/mcp"
    }
  }
}
```

The MCP server provides over 3,000 tools covering all Cloudflare products. Use the Cloudflare skill in your agent harness for guided workflows.

## Operating Instructions Pattern

```markdown
Cloudflare MCP: https://mcp.cloudflare.com/mcp, server name cloudflare, OAuth.
Use the existing MCP connection for account discovery and read-only inventory.
Use existing project Wrangler configuration if present.

Do not change production DNS, activate paid services, or provision new
resources without explicit authorization. Prepare changes locally for review.
```

## Best Practices

1. Always verify the current DNS state before modifying records — read existing records, don't assume.
2. Use Wrangler configuration files (`wrangler.jsonc`, `wrangler.toml`) for Workers projects — don't inline configuration in AI prompts.
3. Leverage Cloudflare's official skills (installed in the agent harness) for guided platform-specific workflows.
4. When using MCP for the first time, verify connectivity with a read-only call (e.g., list accounts) before trusting tool access.
