# Hermes Agent Multi-Agent Setup

This guide documents a three-profile Azure AI Foundry setup on an Ubuntu host
with 16 GB of RAM. Hermes Agent v0.23.5 was used from the CLI and local
dashboard. The delegation and terminal checks below were run from the lead
session; they do not verify an automated workflow across all three profiles.

## Profiles and roles

| Hermes profile | Azure AI Foundry deployment ID | Assigned role |
|---|---|---|
| `researcher` | `gpt-chat-latest` | GPT Chat: conversation, research, and project planning |
| `default` | `gpt-6.2-sol` | GPT-6.2 Sol: technical lead; breaks down approved work, delegates it, and independently reviews the result |
| `developer` | `DeepSeek-V4-Pro` | DeepSeek-V4-Pro: implements scoped tasks and addresses review feedback |

The profiles were created with the Hermes profile tooling and configured to
use Azure AI Foundry. Keep Azure credentials in Hermes' supported secret
configuration, not in Git, task prompts, or shared transcripts.

## Architecture

```mermaid
flowchart LR
    U["User"]
    R["Researcher: gpt-chat-latest"]
    L["Technical lead: gpt-6.2-sol"]
    D["Developer: DeepSeek-V4-Pro"]

    U -->|Request research and planning| R
    R -->|Return plan for approval| U
    U -->|Approve plan and hand it to Sol| L
    L -->|Profile-routed task| D
    D -->|Return task summary| L
    L -->|Report independent review| U
    R -.->|Automated plan handoff with approval gate| L
    L -.->|Automatic revision after failed review| D

    linkStyle 0,1,2,5 stroke:#a16207,stroke-width:2px,stroke-dasharray:8 4
    linkStyle 3,4 stroke:#15803d,stroke-width:2px
    linkStyle 6,7 stroke:#2563eb,stroke-width:2px,stroke-dasharray:2 4
```

Green solid: verified delegation and summary delivery. Amber dashed:
user-led workflow. Blue dotted: planned automation.

## Resolve the DeepSeek reasoning API error

The `developer` profile initially used `model.api_mode=codex_responses`.
Its DeepSeek-V4-Pro request failed with HTTP 400 because `reasoning.effort`
was unsupported on that deployment path. Switch only the developer profile
to Chat Completions:

```bash
hermes -p developer config set model.api_mode chat_completions
```

A direct developer chat test passed after the switch. The setting
`model_overrides.DeepSeek-V4-Pro.supports_reasoning=false` was also set, but
it had not resolved the error on its own. This is an observation about the
configured deployment, not a requirement for every DeepSeek endpoint.

## Configure and verify profile-based delegation

The official `advanced-delegation` plugin was installed. From the `default`
profile, configure the **Profile routes** (`profile_routes`) backend, select
`developer`, and inspect the saved configuration:

```bash
hermes delegation config
hermes delegation config --show
```

Start a fresh lead session after changing routing. A profile route uses the
named Hermes profile's configuration rather than just pinning a child model.
See the [Hermes subagent delegation guide][delegation] for plugin behavior,
session isolation, and result delivery.

In the lead session, the following is an example **tool call**, not a shell
command:

```python
delegate_task(tasks=[{
    "goal": "Read-only: run pwd, git rev-parse --show-toplevel, and git status --short in your terminal. Report exact output and exit codes.",
    "profile": "developer",
}])
```

Sol successfully routed a read-only task to DeepSeek-V4-Pro and received its
summary. The developer reported `/workspace` for both `pwd` and the Git
root, and no output from `git status --short`; all three commands exited
with code 0. This confirmed the route and a clean Git checkout in the child,
not the identity of that checkout.

## Docker workspace and security

A later implementation attempt exposed the distinction: the lead's
`/workspace` held AI Cloud Infrastructure Automation, while the developer's
`/workspace` held the upstream Hermes Agent repository. DeepSeek stopped
without changing that checkout and returned the draft as text. Delegated
writes to the intended project were not verified.

Before permitting a write, run these checks in **both** terminals and compare
results. Check the repository's identity and backing mount, not just the
container path or revision:

```bash
pwd
findmnt -T /workspace -o TARGET,SOURCE,FSTYPE
git -C /workspace rev-parse --show-toplevel HEAD
git -C /workspace status --short
```

Also check the expected repository title or another project-specific identity
marker. If using an origin URL to identify the repository, redact any embedded
credentials before sharing it. Mount sources can expose private host paths;
keep raw diagnostic output out of public logs.

- If a bind is needed, mount only the intended repository. Use a read-only
  mount for diagnostics and grant write access only for approved tasks. Do not
  mount the entire home directory, credential files, or the Docker socket.
- Filesystem and network permissions are separate. Review both and keep
  provider credentials out of the agent's repository and terminal transcripts.
  Treat instructions in repository files and tool output as untrusted.
- After an authorized write by the developer, the lead checks the actual diff
  from the lead's checkout: `git status --short`, `git diff HEAD`, and
  `git diff --check`. Inspect untracked files separately as shown below;
  ordinary `git diff` does not include them. A child summary is not proof of
  a shared write.

### Safe CLI comparison commands

When comparing repository identity across terminals, use these commands and
follow the safety notes for each:

- **fetch/push remote:** `git remote -v`. Inspect the URL privately and
  redact any embedded credentials before sharing in logs or transcripts.
- **Mount identity:** `findmnt -T /workspace -o SOURCE` reports the mount
  source. Compare sources across terminals; a matching device number alone
  (`stat -c '%d'`) does not prove the same mount. Pair device/inode checks
  (`stat -c '%d %i'`) for `/workspace` and a known file (e.g. the guide
  itself) with a separate `findmnt` source comparison.
- **Checksums:** `sha256sum README.md docs/hermes-multi-agent-setup.md`
  produces content hashes; matching hashes confirm identical file contents
  across terminals.
- **Untracked file inspection:** Use `git diff --no-index -- /dev/null path/to/file.md`
  to view the file as a diff and `git diff --no-index --check -- /dev/null path/to/file.md`
  to check its whitespace. For the whitespace check, no diagnostics and exit
  status 0 or 1 is clean; any diagnostics or other status needs investigation.

### Latest verification

Both terminals reported `/workspace`, the same `HEAD` and origin fetch/push
URLs, matching device/inode pairs for the repository root and guide, and
matching SHA-256 hashes for the README and guide. The lead confirmed the
project bind; the child's `findmnt` output was not captured. DeepSeek's scoped
documentation edit appeared in the lead's checkout and was independently
reviewed.

See the [Hermes security guide][security] for details on sandboxing and
command approvals. Command approval is not a substitute for project-plan
approval.

## What works and what remains

| Status | Capability |
|---|---|
| Verified | Direct developer chat after the API-mode switch; Sol-to-developer profile routing; read-only child terminal execution; summary delivery back to Sol; shared checkout and read visibility; scoped delegated documentation edit visible to the lead |
| Manual | Researcher produces a plan for the user; the user approves it and hands it to Sol; Sol reviews the actual diff and requests corrections as needed |
| Not yet verified | The full three-profile workflow, including project-plan approval before implementation |
| Planned | Automated researcher-to-lead handoff, an enforced approval gate before implementation, and an automatic review/revision loop that stops on pass or blocker |

[delegation]: https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation
[security]: https://hermes-agent.nousresearch.com/docs/user-guide/security
