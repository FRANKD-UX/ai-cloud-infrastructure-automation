# AI-Assisted Cloud Infrastructure Automation: Cloudflare and GitHub Pages Deployment

**Document type:** Technical Case Study and Infrastructure Runbook  
**Category:** AI-Assisted Cloud Infrastructure Automation  
**Platforms:** Cloudflare, GitHub, GitHub Pages, Cloudflare Workers  
**Application framework:** Next.js  
**AI providers:** Provider-agnostic — GPT, Claude, DeepSeek and compatible AI agents  
**Implementation status:** Completed and production-validated  
**Last reviewed:** November 2026

---

## 1. Executive Summary

This case study documents an AI-assisted infrastructure configuration and troubleshooting exercise involving Cloudflare, GitHub Pages, Next.js static exports and a custom domain.

The objective was to establish a production-ready hosting configuration in which:

- GitHub Pages serves a statically exported Next.js website.
- Cloudflare manages DNS and provides edge-level security and traffic management.
- The apex domain and `www` hostname resolve consistently.
- HTTPS is enforced.
- Cloudflare Workers do not unintentionally intercept traffic intended for GitHub Pages.
- Static assets are generated with paths appropriate for the production domain.

An AI agent was used to inspect the existing infrastructure, analyse configuration conflicts, assist with Cloudflare changes and support troubleshooting.

The most important technical discovery was that the initial broken-image issue was not caused by missing files, incorrect DNS or a defective Next.js application.

It was caused by **GitHub Actions deployment-context inference**.

GitHub's `configure-pages@v5` action inferred a repository-based deployment path from the repository name. That inferred path was passed into the Next.js build through an environment variable and became embedded in the generated static HTML.

The production site, however, was being served through a custom domain at the domain root.

The resulting mismatch caused the browser to request assets from incorrect URLs.

The resolution was to explicitly define the build environment:

```yaml
env:
  NEXT_PUBLIC_BASE_PATH: ""
  NEXT_PUBLIC_SITE_URL: "https://fatued.co.za"
  STATIC_EXPORT: "true"
```

This prevented the build from using the inferred repository-specific base path.

The implementation demonstrates a reusable methodology for AI-assisted infrastructure engineering across multiple cloud platforms and AI providers.

---

## 2. Objectives and Scope

### 2.1 Objectives

The implementation had the following objectives:

1. Configure Cloudflare DNS for a custom domain.
2. Integrate the domain with GitHub Pages.
3. Resolve conflicting Cloudflare Worker routing.
4. Establish a consistent canonical hostname.
5. Enforce HTTPS.
6. Correct the Next.js static-export configuration.
7. Diagnose and resolve broken asset references.
8. Validate production behaviour independently of the deployment pipeline.
9. Document the process for future reuse.

### 2.2 Scope

The work covered:

- Cloudflare DNS.
- Cloudflare Workers custom-domain bindings.
- GitHub Pages custom-domain configuration.
- GitHub Actions deployment configuration.
- Next.js static export behaviour.
- HTTPS and TLS settings.
- Redirect configuration.
- Static asset validation.
- AI-assisted infrastructure operations.

The work did not require replacing the application's hosting platform or rewriting the application.

### 2.3 Design principles

The implementation followed these principles:

| Principle | Application |
|---|---|
| Provider independence | AI provider selection does not dictate infrastructure architecture |
| Least privilege | AI access should be limited to approved operations |
| Human oversight | Production changes should have appropriate approval |
| Explicit configuration | Domain-sensitive build variables must be defined deliberately |
| Independent validation | Deployment success is not sufficient evidence of production correctness |
| Reversibility | Infrastructure changes should have rollback procedures |
| Documentation | Decisions and validation evidence should be retained |

---

## 3. Architecture

### 3.1 Production architecture

The final intended request flow is:

```text
                    Website Visitor
                           |
                           v
                    fatued.co.za
                           |
                           v
                       Cloudflare
                           |
                     DNS / Edge Layer
                           |
                           v
                      GitHub Pages
                           |
                           v
                    Next.js Static Export
                           |
                +----------+----------+
                |          |          |
                v          v          v
               HTML       CSS        JS
                           |
                           v
                     Static Assets
                    Images / Fonts
```

Cloudflare provides DNS and selected edge-level services.

GitHub Pages serves the website.

Cloudflare Workers remain a separate execution capability and are not required to serve the production custom domain in this architecture.

### 3.2 AI-assisted operational architecture

The AI agent operates outside the production request path.

```text
               Infrastructure Administrator
                            |
                            v
                         AI Agent
                            |
                    Authenticated Access
                            |
              +-------------+-------------+
              |             |             |
              v             v             v
          Cloudflare      GitHub      Documentation
              |             |             |
              v             v             v
          DNS / Workers   Pages / CI     Knowledge Base
```

The AI agent assists with configuration and validation but does not become a production dependency.

### 3.3 Component responsibilities

| Component | Responsibility |
|---|---|
| AI agent | Infrastructure analysis, configuration assistance and documentation |
| Cloudflare DNS | Domain resolution |
| Cloudflare edge | HTTPS, redirects and supported edge services |
| Cloudflare Workers | Optional serverless execution and request processing |
| GitHub Actions | Build and deployment automation |
| GitHub Pages | Static website hosting |
| Next.js | Application build and static export |
| Administrator | Approval, access management and final acceptance |

---

## 4. Initial Infrastructure Assessment

Before making changes, the existing deployment configuration was inspected.

The assessment identified multiple interacting components:

- A Next.js application.
- GitHub Pages hosting.
- A Cloudflare-managed domain.
- A deployed Cloudflare Worker.
- Existing Worker custom-domain bindings.
- Separate GitHub Actions workflows.
- A Next.js build that depended on environment variables.

### 4.1 Multiple deployment pipelines

Two deployment workflows existed.

**GitHub Pages workflow**

The Pages workflow generated a static export and deployed it through GitHub Pages.

It used the output of `actions/configure-pages@v5` to obtain deployment information, including the base path and site origin.

**Cloudflare Workers workflow**

A separate workflow deployed the application to Cloudflare Workers using Wrangler.

The Worker workflow supported deployments from `main` and the feature branch:

`cloudflare/deploy-approved-design`

These workflows represented separate deployment targets.

The existence of both workflows was not inherently incorrect. However, their build environments and production routing responsibilities needed to be clearly separated.

### 4.2 Why this mattered

A static export generated for a repository-based GitHub Pages URL can contain different asset references from an export generated for a custom domain.

The deployment target must therefore be known at build time.

Changing DNS or attaching a custom domain does not automatically regenerate the application's HTML or rewrite existing asset paths.

---

## 5. Cloudflare DNS Configuration

Cloudflare was used to manage the domain's DNS configuration.

For a GitHub Pages custom domain, the typical DNS arrangement is:

- Apex domain: GitHub Pages A records.
- `www` hostname: GitHub Pages CNAME record.

### 5.1 Apex DNS records

GitHub Pages documents the following IPv4 addresses for apex-domain configurations:

| Type | Name | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

These values should be checked against the current GitHub Pages documentation before reuse.

### 5.2 WWW DNS record

A typical configuration is:

| Type | Name | Value |
|---|---|---|
| CNAME | `www` | `FRANKD-UX.github.io` |

The destination must match the actual GitHub account or organisation hosting the Pages site.

### 5.3 Preserve unrelated DNS records

The existing DNS zone contained records for services beyond website hosting, including legacy FTP and mail-related records.

These records must not be removed without understanding their dependencies.

Examples include:

- MX records.
- SPF records.
- DKIM records.
- DMARC records.
- FTP records.
- Mail and POP records.
- Third-party verification records.

The operational principle is simple:

**Only modify DNS records within the approved change scope.**

### 5.4 Proxy configuration

Cloudflare proxy status determines whether requests pass through Cloudflare's proxy layer.

Before changing proxy status:

1. Confirm the destination hosting provider's requirements.
2. Check certificate compatibility.
3. Confirm that the intended traffic flow is supported.
4. Validate application behaviour.
5. Preserve unrelated service records.

Do not assume every record should be proxied.

---

## 6. Cloudflare Workers Routing

### 6.1 Initial routing issue

A Cloudflare Worker had been deployed with custom-domain bindings associated with the apex and `www` hostnames.

A Worker custom-domain binding allows the Worker to handle requests for the configured hostname.

However, GitHub Pages was intended to serve the production website directly.

This introduced an unnecessary competing routing configuration.

### 6.2 Corrective action

The AI agent reported removing the Worker custom-domain bindings associated with:

- The apex hostname.
- The `www` hostname.

The intention was to restore the intended GitHub Pages hosting path.

The Worker itself remained deployed and available through its `workers.dev` address.

### 6.3 Worker deployment versus Worker routing

A deployed Worker does not necessarily handle production traffic.

These are separate concepts:

- Worker deployment: The Worker code exists and is available.
- Worker custom-domain binding: The Worker is associated with a hostname.
- Worker route: Requests matching a route are handled by the Worker.

A Worker can remain deployed without owning the production custom domain.

### 6.4 When Worker routing is appropriate

Worker custom domains and routes are appropriate when the Worker is intentionally responsible for:

- API gateway operations.
- Reverse proxying.
- Edge authentication.
- Request transformation.
- Application execution.
- Static asset delivery.

They should not be configured merely because a Worker exists in the account.

---

## 7. GitHub Pages Custom-Domain Configuration

Cloudflare DNS configuration is only one part of custom-domain hosting.

GitHub Pages must also be configured to recognise the custom domain.

### 7.1 Configure the domain

In the GitHub repository:

1. Open **Settings**.
2. Navigate to **Pages**.
3. Configure the custom domain.
4. Enter `fatued.co.za`.
5. Save the configuration.
6. Allow GitHub to verify DNS.
7. Enable **Enforce HTTPS** when available.

The repository should retain the appropriate GitHub Pages `CNAME` configuration.

### 7.2 Production configuration

The production custom domain was confirmed as:

```text
fatued.co.za
```

HTTPS enforcement was enabled.

The website was accessible through:

```text
https://fatued.co.za
https://www.fatued.co.za
```

This confirmed that the custom-domain hosting configuration was operational.

---

## 8. Root Cause: GitHub Actions Build-Context Inference

This was the most important technical discovery in the implementation.

### 8.1 The problem

The initial assumption was that the broken images were caused by Cloudflare routing or missing static assets.

That assumption was incorrect.

The actual issue originated in the GitHub Pages build environment.

The workflow used GitHub's maintained action:

`actions/configure-pages@v5`

The action automatically detects deployment context and provides values that can be consumed by subsequent build steps.

When the custom-domain build configuration was not explicitly supplied, the deployment context was inferred from the repository.

The repository name was:

```text
fatu-ed
```

The inferred hosting path was:

```text
/fatu-ed
```

The resulting inferred site URL was equivalent to:

```text
https://frankd-ux.github.io/fatu-ed/
```

The action exposed the inferred base path through its output.

The workflow passed that value into the Next.js build.

### 8.2 How the error propagated

The Next.js configuration contained:

```typescript
import type { NextConfig } from "next";

const staticExport = process.env.STATIC_EXPORT === "true";
const basePath = process.env.NEXT_PUBLIC_BASE_PATH || "";

const nextConfig: NextConfig = {
  output: staticExport ? "export" : undefined,
  basePath,
  trailingSlash: staticExport,
  images: {
    unoptimized: staticExport,
  },
};

export default nextConfig;
```

This configuration was valid.

The problem was the value supplied to `NEXT_PUBLIC_BASE_PATH`.

The workflow effectively provided:

```text
NEXT_PUBLIC_BASE_PATH=/fatu-ed
```

Next.js consumed that value during the build.

It then generated static HTML containing asset references such as:

```text
/fatu-ed/images/academy/fatima-fashion-workshop.webp
```

However, the custom domain was serving the application from its root.

The correct asset URL was:

```text
/images/academy/fatima-fashion-workshop.webp
```

The result was a mismatch between the generated application paths and the actual production hosting context.

### 8.3 Why the files were not missing

The static export contained the required image files.

The production server could also return those files when requested through the correct root paths.

The problem was that the generated HTML requested them through the incorrect repository-prefixed path.

This distinction is important:

- The asset existed.
- The hosting platform was responding.
- DNS was resolving.
- The custom domain was operational.
- The generated HTML referenced the wrong URL.

Therefore, this was a build-configuration problem, not an application-code defect.

---

## 9. The Fix: Explicit Build Environment Configuration

### 9.1 Corrected workflow configuration

The GitHub Pages build was corrected by explicitly setting the relevant environment variables.

```yaml
env:
  NEXT_PUBLIC_BASE_PATH: ""
  NEXT_PUBLIC_SITE_URL: "https://fatued.co.za"
  STATIC_EXPORT: "true"
```

The important setting was:

```yaml
NEXT_PUBLIC_BASE_PATH: ""
```

This explicitly defined the production base path as an empty string.

The GitHub Pages action's repository-based inference was no longer used as the Next.js application's base path.

The remaining variables explicitly defined the intended build context:

| Variable | Value | Purpose |
|---|---|---|
| `NEXT_PUBLIC_BASE_PATH` | Empty string | Serve application assets from the domain root |
| `NEXT_PUBLIC_SITE_URL` | `https://fatued.co.za` | Define the production site URL |
| `STATIC_EXPORT` | `true` | Enable Next.js static export |

### 9.2 Why this worked

The custom domain was configured to serve the application from:

```text
https://fatued.co.za/
```

An empty base path ensures that generated asset references are root-relative.

For example:

```text
/images/logo.png
/_next/static/chunks/example.js
```

Instead of:

```text
/fatu-ed/images/logo.png
/fatu-ed/_next/static/chunks/example.js
```

The static export therefore matched the production hosting context.

### 9.3 Generalised solution

For any application using GitHub Pages with a custom domain:

1. Identify whether the site is hosted at the repository URL or a custom domain.
2. Inspect the output of `configure-pages`.
3. Determine whether the build uses an inferred base path.
4. Explicitly define the desired base path.
5. Ensure the framework consumes the intended value.
6. Rebuild the static export.
7. Inspect generated HTML before deployment.
8. Validate the deployed asset URLs.

Do not assume that configuring a custom domain automatically changes the build environment.

---

## 10. Deployment-Context Inference and Configuration Drift

The incident demonstrates a broader infrastructure engineering pattern.

Managed deployment tools often infer configuration from available context.

Examples of contextual inputs include:

- Repository names.
- Branch names.
- Deployment environments.
- Custom domains.
- Framework detection.
- Existing project configuration.
- Provider-specific defaults.

These inferences are useful for standard deployments but can become incorrect when infrastructure is customised.

### 10.1 General failure pattern

```text
       Managed Deployment Action
                  |
                  v
         Detect Deployment Context
                  |
                  v
         Infer Default Configuration
                  |
                  v
          Pass Values to Build
                  |
                  v
        Framework Consumes Values
                  |
                  v
          Generate Static Output
                  |
                  v
        Production Uses Different
           Hosting Configuration
                  |
                  v
            Path Mismatch
```

### 10.2 Preventive approach

Domain-sensitive configuration should be explicit.

Do not rely on deployment-action inference for:

- Base paths.
- Canonical domains.
- Public application URLs.
- API endpoints.
- Environment names.
- Authentication callback URLs.
- Asset prefixes.

### 10.3 Broader applicability

The same principle applies to other deployment platforms.

| Platform | Potential source of configuration inference |
|---|---|
| GitHub Pages | Repository-based URL and deployment context |
| Azure Static Web Apps | Build configuration, environment and application settings |
| Vercel | Project configuration, deployment environment and framework detection |
| Netlify | Site settings, build context and deploy previews |
| Cloudflare Pages | Project settings, build variables and deployment environment |

These platforms have different mechanisms, but the engineering principle remains the same:

**Explicitly define configuration that materially affects production behaviour.**

---

## 11. Canonical Domain and Redirect Configuration

The implementation used the apex domain as the intended canonical hostname.

The desired behaviour was:

```text
https://www.fatued.co.za/about/
                |
                v
https://fatued.co.za/about/
```

The AI agent reported configuring a permanent redirect from `www` to the apex domain.

The reported configuration used a redirect pattern equivalent to:

```text
www.example.com/*
```

Destination:

```text
https://example.com/$1
```

Redirect status:

```text
301 Permanent Redirect
```

The redirect should preserve:

- Request path.
- Query string.
- HTTPS scheme.

### 11.1 Validation

Test representative URLs:

```text
https://www.example.com/
https://www.example.com/about/
https://www.example.com/academy/
https://www.example.com/academy/?source=test
```

Inspect the redirect chain:

```bash
curl -sSIL https://www.example.com/academy/
```

Confirm that the final URL uses the intended canonical hostname.

**Implementation note:** The specific redirect product and rule configuration should be verified in the Cloudflare dashboard. Cloudflare's available rule interfaces can change over time.

---

## 12. HTTPS and Security Configuration

The AI agent reported making the following Cloudflare configuration changes.

| Setting | Reported value |
|---|---|
| Always Use HTTPS | Enabled |
| Minimum TLS | 1.2 |
| HTTP/3 | Enabled |
| Brotli | Enabled |
| HSTS | Enabled |
| HSTS max-age | 31,536,000 seconds |
| HSTS includeSubDomains | Enabled |
| SSL mode | Full |

These values represent the reported implementation configuration and should be independently checked against the Cloudflare dashboard or API before being used as an authoritative security audit record.

### 12.1 Always Use HTTPS

HTTP requests should redirect to HTTPS.

Example:

```text
http://example.com
       |
       v
https://example.com
```

Validate both apex and `www` hostnames.

### 12.2 SSL/TLS mode

Cloudflare supports different SSL/TLS modes.

In general:

- Flexible encrypts the visitor-to-Cloudflare connection but not the Cloudflare-to-origin connection.
- Full encrypts both connections but does not validate the origin certificate.
- Full (strict) validates the origin certificate.

Use the most secure mode compatible with the origin's certificate configuration.

Do not change SSL mode without checking the origin.

### 12.3 HSTS

The reported HSTS configuration used:

```text
max-age=31536000
includeSubDomains
```

This directs browsers to use HTTPS for future requests.

The `includeSubDomains` directive applies the policy to every subdomain.

Before enabling it, verify that all affected subdomains support HTTPS.

This is particularly important where legacy services, email-related hostnames or other applications share the domain.

Do not enable HSTS preload without understanding its additional requirements and operational consequences.

---

## 13. Production Validation

Validation was performed independently of the deployment pipeline.

The objective was to establish whether the production domain and static assets were actually serving the expected content.

### 13.1 Local static export inspection

The generated `out` directory contained:

- Static HTML files.
- Next.js static chunks.
- Academy images.
- Branding images.
- Other website assets.

The Academy page HTML contained a root-relative asset reference:

```html
<img src="/images/academy/fatima-fashion-workshop.webp" />
```

This was the expected reference for a root-hosted custom domain.

### 13.2 Production image validation

Python's standard library was used to test production asset URLs.

The following results were obtained:

| Requested path | HTTP status | Result |
|---|---:|---|
| `/images/academy/fatima-fashion-workshop.webp` | 200 | Successful |
| `/fatu-ed/images/academy/fatima-fashion-workshop.webp` | 404 | Incorrect base path |
| `/images/branding/general-trading-emblem.png` | 200 | Successful |

The successful WebP response included:

```text
Content-Type: image/webp
Content-Length: 222742
```

The successful PNG response included:

```text
Content-Type: image/png
Content-Length: 77900
```

The response signatures were consistent with the expected image formats.

### 13.3 Reusable Python validation script

The following script can be used to validate static asset paths on another deployment.

```python
import urllib.request
import urllib.error

base_url = "https://example.com"

paths = [
    "/images/logo.png",
    "/images/academy/workshop.webp",
    "/_next/static/chunks/example.js",
]

for path in paths:
    url = base_url + path

    print(f"\n===== {url} =====")

    request = urllib.request.Request(
        url,
        headers={"User-Agent": "Mozilla/5.0"},
        method="GET",
    )

    try:
        with urllib.request.urlopen(request, timeout=15) as response:
            print("Status:", response.status)
            print("Final URL:", response.url)
            print("Content-Type:", response.headers.get("Content-Type"))
            print("Content-Length:", response.headers.get("Content-Length"))

    except urllib.error.HTTPError as error:
        print("HTTP Error:", error.code)

    except Exception as error:
        print("Request failed:", repr(error))
```

Replace the sample paths with assets that actually exist in the application.

### 13.4 Browser validation

Browser developer tools provide another useful validation layer.

1. Open the production website.
2. Press F12.
3. Select Network.
4. Filter by Img, JS or CSS.
5. Reload the page.
6. Inspect failed requests.
7. Check the requested URL and HTTP status.
8. Inspect the Console for JavaScript errors.

A page returning HTTP 200 does not guarantee that every asset is loading correctly.

### 13.5 Validation conclusion

The production image tests demonstrated that the root-level assets were accessible.

The repository-prefixed URL returned 404.

This confirmed the base-path mismatch and supported the diagnosis that the issue originated in the generated asset URLs rather than missing files.

---

## 14. AI-Assisted Infrastructure Workflow

The implementation supports a reusable six-stage operational methodology.

### Stage 1: Discovery

The AI agent inspects the environment.

It identifies:

- Hosting provider.
- DNS provider.
- Custom domain.
- Existing routes and bindings.
- Deployment workflows.
- Build variables.
- Security configuration.

### Stage 2: Analysis

The agent establishes the difference between the current and desired infrastructure states.

It identifies:

- Conflicting routing.
- Configuration drift.
- Incorrect deployment assumptions.
- Security risks.
- Potential service interruptions.

### Stage 3: Planning

The agent produces a change plan containing:

- Resources to modify.
- Current configuration.
- Desired configuration.
- Dependencies.
- Potential impact.
- Validation steps.
- Rollback procedures.

### Stage 4: Approval and execution

The administrator approves high-impact changes.

The agent executes only the authorised operations.

### Stage 5: Independent validation

The agent or administrator verifies the results through:

- Provider dashboards.
- API responses.
- DNS queries.
- HTTP requests.
- Browser testing.
- Build artefact inspection.

### Stage 6: Documentation

The final state is recorded.

The documentation includes:

- Technical decisions.
- Actual changes.
- Validation evidence.
- Known limitations.
- Outstanding risks.
- Rollback procedures.

---

## 15. Security and Governance

AI-assisted infrastructure operations introduce additional access-control and governance requirements.

An AI agent should be treated as an automation identity.

It should not receive unrestricted administrative access merely because it can perform useful infrastructure tasks.

### 15.1 Access management

Prefer:

- Scoped API tokens.
- Least-privilege permissions.
- Separate development and production access.
- Explicit approval for destructive operations.
- Short-lived credentials where supported.
- Auditable authentication.

Avoid:

- Sharing account passwords.
- Granting unrestricted administrator access.
- Storing credentials in source code.
- Exposing secrets in prompts or logs.
- Reusing production credentials across unrelated projects.

### 15.2 Credential management

Store credentials in appropriate secret-management systems.

For GitHub Actions, use repository or environment secrets and supported federated authentication mechanisms where appropriate.

Do not commit:

```text
.env
.env.local
*.pem
*.key
credentials.json
cloudflare-token.txt
```

A `.gitignore` file does not replace secret scanning or access controls.

### 15.3 Human approval boundaries

The following operations should generally require human approval:

- DNS record deletion.
- Domain transfers.
- Production hostname reassignment.
- Worker route removal.
- SSL/TLS changes.
- Firewall changes.
- Access-token creation or revocation.
- Destructive infrastructure operations.

### 15.4 Change records

Record each infrastructure change.

| Field | Description |
|---|---|
| Change ID | Unique identifier |
| Requested by | Requesting administrator |
| Executed by | AI agent or human |
| Target | Resource being changed |
| Previous state | Original configuration |
| New state | Updated configuration |
| Approval | Approval record |
| Validation | Test evidence |
| Rollback | Recovery procedure |
| Timestamp | UTC execution time |

---

## 16. Rollback Procedures

Prepare rollback instructions before changing production infrastructure.

### 16.1 DNS rollback

1. Record the original DNS configuration.
2. Identify the modified records.
3. Restore previous values if required.
4. Confirm DNS resolution.
5. Validate dependent services.
6. Confirm website availability.

### 16.2 Worker routing rollback

1. Record the original custom-domain bindings and routes.
2. Record the Worker deployment version.
3. Restore the previous configuration only if required.
4. Confirm the intended production routing.
5. Test all affected hostnames.

Do not restore a Worker binding simply because the Worker remains deployed.

### 16.3 GitHub Pages rollback

1. Identify the last known-good deployment.
2. Restore the previous build configuration if necessary.
3. Re-run the GitHub Actions workflow.
4. Confirm the generated static export.
5. Verify the custom domain and assets.

### 16.4 Build configuration rollback

If a new build produces incorrect asset paths:

1. Inspect the workflow environment.
2. Inspect `configure-pages` outputs.
3. Inspect `NEXT_PUBLIC_BASE_PATH`.
4. Inspect the Next.js configuration.
5. Restore the previous known-good build configuration if necessary.
6. Rebuild and validate the generated HTML before deployment.

Do not attempt to fix an incorrect build path by changing DNS.

### 16.5 HTTPS rollback

Avoid disabling HTTPS enforcement as an initial response to certificate or routing problems.

Investigate:

- Certificate validity.
- Origin TLS configuration.
- Cloudflare SSL mode.
- DNS resolution.
- Redirect loops.
- Hostname mismatches.

Any temporary reduction in security controls should be explicitly approved and time-limited.

---

## 17. Lessons Learned

### 17.1 Managed deployment actions can infer incorrect context

Automatic configuration is useful, but it is not always appropriate for customised deployments.

A repository-based default can conflict with a custom-domain deployment.

Explicitly define production build variables.

### 17.2 Build-time configuration is part of infrastructure

Environment variables such as base paths and public URLs can materially affect the generated application.

They should be treated as infrastructure configuration, not merely application preferences.

### 17.3 DNS changes do not rewrite static exports

Attaching a custom domain changes the hosting context.

It does not automatically regenerate HTML or rewrite existing asset URLs.

A new build must use the correct environment.

### 17.4 Deployment success is not production validation

A successful GitHub Actions run does not guarantee that the website is functioning correctly.

Validate the actual production domain and its assets.

### 17.5 A deployed Worker does not need to own the production domain

Separate deployment from routing.

A Worker may remain available for other purposes without intercepting the GitHub Pages production hostname.

### 17.6 Preserve unrelated infrastructure

DNS records frequently support other business services.

Avoid unnecessary changes.

### 17.7 AI reports must be independently verified

An AI agent reporting a successful change is not equivalent to independent proof.

Use provider dashboards, API responses, logs and external tests.

### 17.8 Documentation is part of infrastructure delivery

Record the final state and the reasoning behind configuration choices.

This prevents the same problems from recurring.

---

## 18. Reusable Deployment Checklist

### Discovery

- [ ] Identify the hosting platform.
- [ ] Identify the DNS provider.
- [ ] Identify the canonical hostname.
- [ ] Inspect DNS records.
- [ ] Inspect Worker routes and bindings.
- [ ] Inspect GitHub Pages settings.
- [ ] Inspect deployment workflows.
- [ ] Identify framework-specific build configuration.
- [ ] Identify legacy services dependent on DNS.

### Planning

- [ ] Document the current architecture.
- [ ] Document the desired architecture.
- [ ] Identify conflicting routes.
- [ ] Identify inferred deployment variables.
- [ ] Document intended build variables.
- [ ] Document DNS changes.
- [ ] Document security implications.
- [ ] Prepare rollback procedures.
- [ ] Obtain required approvals.

### Implementation

- [ ] Configure apex DNS.
- [ ] Configure `www` DNS.
- [ ] Remove conflicting Worker bindings if approved.
- [ ] Configure GitHub Pages custom domain.
- [ ] Set the correct base path.
- [ ] Set the canonical site URL.
- [ ] Enable the intended static-export configuration.
- [ ] Configure HTTPS.
- [ ] Configure canonical redirects.
- [ ] Preserve unrelated DNS records.

### Build validation

- [ ] Inspect `configure-pages` outputs.
- [ ] Confirm the intended base path.
- [ ] Confirm the production site URL.
- [ ] Confirm framework configuration.
- [ ] Generate a fresh static export.
- [ ] Inspect generated HTML.
- [ ] Confirm asset URLs do not contain unintended prefixes.
- [ ] Confirm expected files exist in the export directory.

### Production validation

- [ ] Verify DNS resolution.
- [ ] Verify apex-domain access.
- [ ] Verify `www` access.
- [ ] Verify HTTPS redirects.
- [ ] Verify canonical hostname redirects.
- [ ] Verify TLS certificate validity.
- [ ] Verify static assets.
- [ ] Verify JavaScript and CSS.
- [ ] Inspect browser Network output.
- [ ] Inspect browser Console output.
- [ ] Confirm the intended hosting destination.

### Documentation and handover

- [ ] Record configuration changes.
- [ ] Record validation evidence.
- [ ] Record outstanding risks.
- [ ] Record rollback procedures.
- [ ] Remove temporary credentials and access.
- [ ] Update the infrastructure knowledge base.

---

## 19. Conclusion

This implementation demonstrates how AI agents can assist with practical cloud infrastructure engineering.

The AI provider is interchangeable. GPT, Claude, DeepSeek and other capable agents can participate in the same operational methodology, provided they have appropriate tool access and permissions.

The most important outcome was not simply getting the website online.

It was identifying the relationship between:

- Managed deployment-action inference.
- Build-time environment variables.
- Framework configuration.
- Static-export output.
- Production domain routing.

The issue was resolved by explicitly defining the intended production build environment rather than modifying application code or making unnecessary DNS changes.

The broader lesson is that cloud infrastructure and application build configuration must be treated as one deployment system.

**AI should accelerate infrastructure engineering while preserving human accountability, explicit configuration, independent validation and operational control.**

---

## 20. Official References

The following documentation should be treated as the authoritative source for current platform behaviour.

### Cloudflare

- DNS: https://developers.cloudflare.com/dns/
- Workers: https://developers.cloudflare.com/workers/
- Workers Custom Domains: https://developers.cloudflare.com/workers/configuration/routing/custom-domains/
- SSL/TLS: https://developers.cloudflare.com/ssl/
- URL forwarding and redirects: https://developers.cloudflare.com/rules/url-forwarding/

### GitHub

- GitHub Pages: https://docs.github.com/en/pages
- Custom domains: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
- GitHub Actions: https://docs.github.com/en/actions
- `actions/configure-pages`: https://github.com/actions/configure-pages

### Next.js

- Static exports: https://nextjs.org/docs/app/guides/static-exports
- `basePath`: https://nextjs.org/docs/app/api-reference/config/next-config-js/basePath

### Maintenance

Cloud-provider interfaces, action versions, API permissions and product capabilities change over time.

Review official documentation before reusing configuration instructions in production.
