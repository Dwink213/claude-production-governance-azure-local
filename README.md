<!--
  Copyright (c) 2026 Dustin Winkler, AWACS LLC
  Licensed under Apache 2.0 (code) / CC BY-NC 4.0 (methodology)
  https://awacs.ai | github.com/Dwink213 | dustin@awacs.ai
-->

# Claude Governance Framework — Azure Local + Rubrik on WDAC

> **Policy-as-code for AI agents operating in production infrastructure.**
> Every rule in this repo traces back to a specific production failure.

**[awacs.ai](https://awacs.ai)** | [Training](https://awacs.ai/training) | [LinkedIn](https://linkedin.com/in/dustin-winkler-nc) | [GitHub](https://github.com/Dwink213)

---

## The Story Behind This Repo

In March 2026, a Claude Code agent locked me out of a production Azure Local cluster
in Western Europe.

I was sitting in North Carolina. The cluster had four nodes. Azure Arc SSH was the only
access path — no VPN, no RDP, no physical access, no serial console.

The agent was deploying Rubrik Backup Service to a WDAC-enforced environment. It was
doing exactly what I asked. It hardened SSH. It followed security best practices.

**The problem:** it was using SSH to do the work.

One line — `ListenAddress 127.0.0.1` in `sshd_config` — cut off the Arc SSH proxy,
which connects via IPv6 loopback `[::1]:22`, not IPv4. Complete lockout. Production
infrastructure. 4,000 miles away.

Recovery took 90 minutes via WinRM lateral movement from a sibling node. Zero data loss.
Nobody touched a physical server.

Then I wrote down exactly what went wrong. Eight root causes. Four categories. Every one
traceable to a specific decision. Then I turned each root cause into a hard rule. Then I
encoded those rules into a file that loads automatically before every Claude Code session.

**That file is `CLAUDE.md`. This repo is the governance framework built around it.**

---

## What This Repo Is

A production-derived, sanitized reference implementation of the
**AWACS Two-Tier Claude Governance Framework** — applied to a real deployment:

- **4-node Azure Local HCI cluster** (Dell AX-760, Windows 10.0.26100)
- **Rubrik Backup Service** on WDAC Enforced mode (undocumented procedure — see below)
- **Azure Arc SSH** as the only access path (no VPN, no RDP)
- **IaC observability stack** — one command deploys 7 Azure Monitor modules
- **Restore validation** — VM Live Mount, full export, Arc identity persistence testing

Everything in this repo was built and operated through a single terminal using
Claude Code as the execution engine — from North Carolina, against infrastructure
in Western Europe.

---

## The Two-Tier Governance Architecture

```
~/.claude/CLAUDE.md       ← Global layer
                            8 CORE RULES
                            Loads on EVERY Claude Code session, every project
                            Universal production safety rules
                            Derived from the 2026-03-13 lockout incident

./CLAUDE.md               ← Project layer (this repo)
                            Environment-specific constraints
                            Procedure documentation
                            Known issues and gotchas
                            Node/resource state tracking
```

The global layer loads automatically before every session.
The project layer adds environment-specific context on top.
Neither overrides the other. They compound.

---

## The 8 CORE RULES

These live in `~/.claude/CLAUDE.md`. They apply universally — every project, every session.

| # | Rule | Root Cause |
|---|------|-----------|
| 1 | NEVER modify `sshd_config` | AI hardened SSH, broke IPv6 loopback, caused complete Arc SSH lockout |
| 2 | NEVER open firewall ports without approval | Blast radius not evaluated pre-execution |
| 3 | NEVER enable or modify WinRM | WinRM is the break-glass recovery path — protect it |
| 4 | NEVER touch security policies without per-node confirmation | WDAC changes affect the entire node |
| 5 | NEVER modify security service configs or registry keys | No diff preview, no rollback path |
| 6 | NEVER restart sshd without pre-approval | If sshd breaks, all remote access is gone |
| 7 | Before any command: state what, show command, explain what breaks, wait for approval | AI executed before operator understood consequences |
| 8 | Config changes: show a diff, not a full rewrite | Full rewrites hide what actually changed |

**Stop Flailing Rule:** After 3 failed attempts with the same approach — stop. State
what was tried. Ask for a different direction.
*(Root cause: AI retried Arc Run Commands 6+ times after they were already documented
as unreliable in the same session.)*

**Rollback-Ready Rule:** Before any config change, state the rollback command.
If no rollback exists without losing access — don't make the change.

---

## The WDAC + Rubrik Procedure Nobody Documented

Windows Defender Application Control in Enforced mode blocks Rubrik RBS binaries by
default on Azure Local clusters. Rubrik's shipped WDAC policy doesn't work (known
internal issue, not published to customers).

The fix: a FilePath-based supplemental policy with 16 allow rules and 2 hash rules,
applied through a specific per-node sequence that works over Arc SSH.

**The sequence (per node):**
1. Verify WDAC cmdlets available (`Get-ASLocalWDACPolicyMode` — per-node, not cluster-wide)
2. Switch to Audit Mode (`Enable-ASLocalWDACPolicy -Mode Audit`)
3. Install RBS MSI (node pulls directly from CDM — do NOT pipe through Arc SSH tunnel)
4. Deploy supplemental WDAC policy via stdin pipe (`WriteAllText`, not `Set-Content`)
5. Switch back to Enforced Mode
6. Restart RBS, verify both processes (`rba` port 12801 + `rbs` port 12800)
7. Open firewall ports — CDM subnet `/24`, not just the VIP
8. Register with CDM via GraphQL mutation
9. Verify `CONNECTED` + `UPGRADED` status in RSC

Full commands with expected outputs: `CLAUDE.md` → RBS Deployment section.

---

## The Trust Boundary

The most important pattern in this repo is not the rules. It's the division of labor.

| Human carries | AI carries |
|:-------------|:--------------|
| Infrastructure judgment — which node first, when to pause, blast radius | Command construction — PowerShell, Azure CLI, API syntax |
| Business context — production cluster, team offshift, zero physical access | Error pattern recognition — catching OCR transpositions, API field mismatches |
| Security judgment — Key Vault references, not credentials in prompts | Base64 chunking for file transfer over slow tunnels |
| Decision authority — nothing runs without explicit approval | GraphQL query construction, OAuth2 flows |

The human is the decision node. The AI is the execution engine. When this boundary is
maintained, a single operator can manage 4 cluster nodes across an ocean from one terminal.

---

## Credential Security Model

AI never sees credentials. It sees Key Vault references.

```powershell
# What Claude Code generates — a reference pattern, not a value
az keyvault secret show \
  --vault-name <your-keyvault> \
  --name rubrik-client-id \
  --query value -o tsv
```

Two separate Key Vaults. Two separate purposes. No credential ever appears in a prompt,
a log, or a session checkpoint. This is non-negotiable.

---

## The Observability Stack

One command. 7 modules. Full HCI cluster visibility.

```bash
az deployment group create \
  --resource-group <your-resource-group> \
  --template-file infra/main.bicep \
  --parameters infra/parameters/<your-cluster>.bicepparam
```

Deploys: Log Analytics Workspace + Data Collection Rule + Azure Monitor Agent on all
Arc nodes + DCR associations + 4 alert rules (heartbeat, CPU, disk, memory) +
Azure Workbook (5-section interactive view) + Portal Dashboard (summary tiles).

Expected cost: ~$0/month for 4 nodes. Default DCR collects 500MB-1GB/month —
within the 5GB free tier. Production-grade observability at near-zero cost.

---

## Repo Structure

```
CLAUDE.md                          ← The main artifact — project-layer governance
README.md                          ← You are here
POST-INSTALL-CLEANUP.md            ← What was removed after deployment completed
LICENSE                            ← Apache 2.0 + CC BY-NC 4.0

docs/
  arc-ssh-node-setup-runbook.md    ← 5-minute-per-node Arc SSH key auth setup
  rca-2026-03-13-sshd-lockout.md  ← Full RCA — the founding incident
  azure-local-monitoring-strategy.md

infra/                             ← Bicep IaC observability stack
  main.bicep                       ← Orchestrator — deploys all 7 modules
  modules/                         ← law, dcr, ama-extension, dcr-association,
                                       alerts, workbook, dashboard

scripts/
  rubrik-monitor.ps1               ← Rubrik API health monitor (OAuth2 + GraphQL)
  check-snapshot-status.ps1        ← Snapshot history queries
  query-vm.ps1                     ← HyperV VM discovery via Rubrik RSC
  snapshot-vm.ps1                  ← On-demand snapshot trigger

RubrikKB/
  rubrik-azure-local-kb.md         ← 530-line KB compiled from training data
  rbs-deployment-process.md        ← Condensed 11-step deployment procedure
  WDAC-Workaround.md               ← The FilePath supplemental policy procedure
```

---

## Known Gotchas — The Hard-Won List

Things that burned us. Not in any standard documentation.

**1. Arc SSH uses IPv6 loopback `[::1]:22`.**
`ListenAddress 127.0.0.1` cuts off the Arc proxy entirely. Result: HTTP 503. Don't
touch `sshd_config` at all — the default is correct.

**2. Admin SSH keys on Windows OpenSSH go in `C:\ProgramData\ssh\administrators_authorized_keys`.**
Not `~/.ssh/authorized_keys`. Wrong location breaks ALL auth including password. ACL
must be `SYSTEM:(F)` + `BUILTIN\Administrators:(F)` with inheritance removed.

**3. SSH key deployment via WinRM requires `[System.IO.File]::WriteAllText()`.**
`Set-Content` wraps long strings based on remote console width. A 400-character SSH
public key split across two lines is an invalid key.

**4. Arc Run Commands on HCI nodes are unreliable.**
They return exit code 0 with no output even when commands never execute.
Don't use for recovery or automation. Use Arc SSH.

**5. `Invoke-Command` between cluster nodes works without `-Credential`.**
Kerberos passthrough on the same subnet handles it. Passing `-Credential` explicitly
causes Access Denied (double-hop Kerberos delegation issue).

**6. `net user` prompts interactively for passwords over 14 characters.**
Use `New-LocalUser` with `ConvertTo-SecureString` for non-interactive account creation.

**7. WDAC per-node vs cluster-wide cmdlets.**
`Get-ASLocalWDACPolicyMode` works over Arc SSH.
`Get-ASWDACPolicyMode` (cluster-wide) requires CredSSP and fails.

**8. Rubrik RSC GraphQL uses polymorphic union types.**
Always use inline fragments:
```graphql
... on GlobalSlaReply { name, description }
... on ClusterSlaDomain { name, fid }
```
Bare field queries on the base type will fail.

**9. CDM connects from per-node IPs, not just the VIP.**
Firewall rules scoped to only the VIP leave 3 of 4 CDM nodes unable to reach RBS.
Use the `/24` subnet.

**10. `--local-user` in `az ssh arc` does NOT mean local Windows account.**
It means "use key/password auth instead of Azure AD auth."
Domain accounts work fine with it.

---

## How to Adapt This Framework

This is a reference implementation, not a plug-and-play tool.

The governance patterns transfer to any environment where:
- An AI agent has direct execution access to infrastructure
- Physical access to hardware is not available
- A wrong command can sever all remote access
- Recovery requires pre-planned lateral paths

**To adapt:**
1. Fork the repo
2. Replace placeholder values with your environment specifics
3. Update the NEVER-modify list in `CLAUDE.md` to reflect your access paths
4. Update the Rollout Gate checklist for your deployment sequence
5. Add known issues as you discover them
6. When something breaks — write it down, find the root cause, add a rule

The framework gets stronger every time something goes wrong. That is the design.

---

## The Deployment Timeline

| Date | What Happened |
|------|--------------|
| 2026-03-11 | Research phase — compiled 530-line KB from training data when vendor docs were behind SSO paywall |
| 2026-03-13 AM | Established Arc SSH key auth on all 4 nodes after 3 failed access methods |
| 2026-03-13 PM | **The lockout incident** — sshd_config modified, complete loss of access, 90-minute recovery, 8 CORE RULES written |
| 2026-03-16 | RBS deployed on all 4 nodes with WDAC supplemental policy — original mission complete |
| 2026-03-17 | Bicep observability stack deployed — 7 modules, one command, data flowing in 10 minutes |
| 2026-03-18 | WinSrv1 test VM deployed, first Rubrik snapshot taken |
| 2026-03-19 | Restore testing — Live Mount discovery, full VM export, GraphQL schema introspection |

Session checkpoints with exact commands and outputs: `RubrikKB/session-checkpoint-*.md`

---

## The Compounding Thesis

Session 1: no access to any live system, no vendor documentation accessible.
Session 8: live VM restore using GraphQL patterns introspected in real time from a
production API — on infrastructure managed entirely via Arc SSH from one terminal.

That distance is 7 sessions of compounding, not 7 sessions of effort.

Every failure produced a rule. Every rule prevented the next failure. The CLAUDE.md
files are institutional memory made executable. This is the mechanism that makes
AI-assisted infrastructure work compound instead of spiral.

---

## About AWACS

**[AWACS LLC](https://awacs.ai)** teaches infrastructure engineers how to work
*through* AI rather than beside it — specifically, how to understand and operate
within the trust boundary between human judgment and AI execution.

This repo is part of the **AWACS Claude Governance Framework** — a growing library of
production-derived governance patterns for AI-assisted infrastructure operations.

**Training:** [awacs.ai/training](https://awacs.ai/training)
2-day hands-on workshops teaching the AWACS methodology on real Azure environments
with Claude Code as the deployment orchestrator.

**LinkedIn:** [linkedin.com/in/dustin-winkler-nc](https://linkedin.com/in/dustin-winkler-nc)
Weekly posts on AI operations, infrastructure governance, and production incidents.

**GitHub:** [github.com/Dwink213](https://github.com/Dwink213)
All public governance framework repos live here.

---

## Prerequisites (To Run This Yourself)

```bash
# Azure CLI with extensions
az extension add --name ssh
az extension add --name connectedmachine

# PowerShell 7 — do NOT use PowerShell 5.1 from Git Bash
# PS 5.1 has Microsoft.PowerShell.Security module loading failures

# Claude Code
npm install -g @anthropic-ai/claude-code

# Then: open the repo in VS Code, run 'claude' from the terminal
# CLAUDE.md loads automatically — full context from session 1
```

---

## License

Copyright (c) 2026 Dustin Winkler, AWACS LLC

**Code and templates:** Apache License 2.0 — use freely with attribution.

**Methodology documentation:** CC BY-NC 4.0 — share freely with attribution,
no commercial use without permission.

Contact [dustin@awacs.ai](mailto:dustin@awacs.ai) for commercial licensing.

See [LICENSE](LICENSE) for full terms.

---

*First rule written 4,000 miles from the hardware.*
*[awacs.ai](https://awacs.ai) — Raleigh, NC — March 2026*
