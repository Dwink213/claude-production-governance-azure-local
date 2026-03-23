<!--
  Copyright (c) 2026 Dustin Winkler, AWACS LLC (awacs.ai)
  Licensed under Apache 2.0 (code) / CC BY-NC 4.0 (methodology)
  github.com/Dwink213 | awacs.ai | dustin@awacs.ai
  Part of the AWACS Claude Governance Framework
-->

# CLAUDE.md

> **This file is a sanitized version of a production CLAUDE.md used during a real
> Azure Local + Rubrik Backup Service deployment on a WDAC-enforced 4-node HCI cluster.
> It is part of the AWACS AI Governance Framework.**
>
> **See:** [github.com/Dwink213](https://github.com/Dwink213)
>
> The HARD RULES section is the core artifact. Every rule traces back to a specific
> production failure. Read the RCA before modifying anything.

---

## Project Purpose

Rubrik Backup Service (RBS) deployment and restore validation on a WDAC-enforced
Azure Local (Azure Stack HCI) cluster. RBS is deployed on all 4 nodes with a WDAC
supplemental FilePath policy. The project is now in the **restore testing phase** —
validating that Rubrik restores work correctly and determining whether Azure Arc
identity survives a restore.

## Key Architecture

- **4 target nodes:** `<node01>` through `<node04>` (Dell AX-760, Windows 10.0.26100)
- **Rubrik CDM:** `<cdm-name>` v9.3.3 at `<your-rubrik-cdm-hostname>.rubrik.com`
- **Access method:** Azure Arc SSH (`az ssh arc`) — WinRM port 5985 is blocked by
  node firewall. Arc SSH tunnels through Azure control plane, no VPN required.
- **Access credentials:** SSH private key stored in Key Vault `<node-keyvault-name>`
  as secret `ssh-private-key`. Retrieve with
  `az keyvault secret show --vault-name <node-keyvault-name> --name ssh-private-key`.
  Do NOT reference local file paths for the SSH key — always use Key Vault as the
  authoritative source.
- **Node access accounts:** Two accounts on every node: `<DOMAIN>\<domain-service-account>`
  (domain account, primary) and `<local-backup-admin>` (local backup admin). Both have SSH key
  auth via `C:\ProgramData\ssh\administrators_authorized_keys`. <local-backup-admin> password
  in Key Vault as `<local-backup-admin>-password`.
- **Current phase:** Restore testing. RBS deployment is complete on all 4 nodes.
  Do NOT re-run RBS install steps.

---

## Directory Structure

```
.env.<cluster>              # Live credentials (gitignored) — all fields populated
.env.<cluster>.template     # Template with placeholders for setup
RubrikKB/                   # Knowledge base, policies, session checkpoints
  RBS_AL_Working_FilePath_Policy.xml  # Supplemental WDAC policy (16 FilePath + 2 hash rules)
  rubrik-azure-local-kb.md            # 530-line compiled KB (prerequisites, known issues, troubleshooting)
  WDAC - Workaround.docx             # Rubrik internal workaround instructions (primary source)
  session-checkpoint-*.md             # Per-session progress documentation
  Azure_Rubrik Functions/
    test-rubrik-graphql.ps1           # API auth flow + GraphQL query patterns
docs/
  arc-ssh-node-setup-runbook.md       # Proven workflow for Arc SSH key auth + <local-backup-admin> setup
  rca-2026-03-13-sshd-lockout.md     # Full RCA of the sshd_config lockout incident
  azure-local-global-monitoring-strategy.md
infra/                      # Bicep IaC for HCI observability stack
  main.bicep                          # Orchestrator — deploys all modules
  modules/
    law.bicep                         # Log Analytics Workspace
    dcr.bicep                         # Data Collection Rule (events + perf counters)
    ama-extension.bicep               # Azure Monitor Agent extension on Arc nodes
    dcr-association.bicep             # DCR to node associations
    alerts.bicep                      # 4 alert rules (heartbeat, CPU, disk, memory)
    workbook.bicep                    # Azure Workbook (5-section observability view)
    dashboard.bicep                   # Portal Dashboard with summary tiles
scripts/
  rubrik-monitor.ps1                  # Rubrik API health monitor
  ⚠️ 01-lock-sshd-localhost.ps1      # DO NOT RUN — sets ListenAddress 127.0.0.1, breaks Arc SSH
  setup-node01.ps1                    # Original node setup script — DO NOT RUN, caused the 2026-03-13 lockout
logs/                       # Deployment logs (populated during execution)
```

---

## HARD RULES — Node Safety (DO NOT VIOLATE)

> These rules exist because an AI session broke node access on 2026-03-13 by
> modifying `sshd_config`. These are non-negotiable. Every rule traces back to a
> specific root cause in the formal RCA (`docs/rca-2026-03-13-sshd-lockout.md`).
>
> **See also:** Global CORE RULES in `~/.claude/CLAUDE.md` — 8 universal production
> safety rules derived from the same incident.

### NEVER modify on any HCI node:
- `sshd_config` (`C:\ProgramData\ssh\sshd_config`) — NEVER rewrite, replace, or remove lines
- `ListenAddress` in sshd — Arc SSH proxy connects via IPv6 `[::1]:22`. If you set
  `127.0.0.1` only, Arc SSH breaks with 503. Leave the default (listen on all interfaces).
- Firewall rules — do NOT open inbound ports (22, 5985, 5986, 3389, or ANY other)
  **EXCEPT:** ports explicitly approved for your backup agent are the only exception —
  document them here before enabling
- WinRM configuration — do NOT enable, start, or modify WinRM on nodes
- Windows Defender / WDAC policies — do NOT disable or switch to audit mode without
  EXPLICIT user confirmation per-node
- Group Policy or Local Security Policy settings
- Service startup types for security-related services (sshd, WinRM, Defender, etc.)
- Registry keys under `HKLM\SYSTEM\CurrentControlSet\Services`

### NEVER run on nodes without user approval:
- `Restart-Service sshd` — if sshd breaks, you lose all remote access
- `Set-Content` or `Out-File` targeting ANY config file under `C:\ProgramData\`
- `netsh advfirewall` or `New-NetFirewallRule`
- `azcmagent config set` — modifies Arc agent behavior
- `Enable-PSRemoting` or `winrm quickconfig`
- Any command that stops, restarts, or reconfigures a Windows service

### Before ANY node-side command:
1. State what you're about to do and WHY
2. Show the exact command
3. Explain what breaks if it fails
4. Wait for explicit user approval
5. If it's a config file change — show a diff, not a full rewrite

### Stop Flailing Rule
After 3 failed attempts with the same approach: **stop**. State what was tried,
explain why it isn't working, and ask for a different direction. Continuing to retry
a known-broken approach is how 60 minutes gets wasted on a dead end.
*(Root cause: AI retried Arc Run Commands 6+ times after they were already documented
as unreliable in the same session.)*

### Rollback-Ready Rule
Before any config file change: state the rollback command. If no rollback exists
without losing access, **do not make the change**.
*(Root cause: sshd_config was modified with no stated recovery path if access broke.)*

---

## Arc SSH — The Correct Setup (Do Not Improvise)

Arc SSH works through the Arc agent tunnel. The ONLY setup needed is:

1. Install the OpenSSH extension from Azure Portal (Extensions blade on the Arc machine)
2. Run `azcmagent config set incomingconnections.ports 22 --add` on the node
   (one-time, requires initial Cloud Shell password login)
3. Deploy SSH public key to `C:\ProgramData\ssh\administrators_authorized_keys`
   with strict ACL (`SYSTEM:(F)` + `BUILTIN\Administrators:(F)`, inheritance removed)
4. Connect with:
   ```bash
   az ssh arc --resource-group <resource-group> --name <node> \
     --local-user <domain-service-account> \
     --private-key-file <path-to-key>
   ```

Full step-by-step workflow: `docs/arc-ssh-node-setup-runbook.md`

**Do NOT:**
- Edit `sshd_config`
- Open port 22 in the firewall
- Change `ListenAddress`
- Modify `AllowUsers` / `DenyUsers`
- Touch anything in `C:\ProgramData\ssh\` EXCEPT `administrators_authorized_keys`

**If `az ssh arc` fails:**
- `503 error` = sshd not listening on `[::1]:22` (IPv6 loopback) — Arc proxy uses IPv6
- `404 error` = `azcmagent config set incomingconnections.ports 22` not run yet
- `Timeout` = Arc agent disconnected — check portal for agent heartbeat
- The problem is almost NEVER `sshd_config`. Do NOT edit it.

---

## RBS Deployment — Proven End-to-End Procedure

*Validated on node01, 2026-03-16. Follow exactly for remaining nodes.*

### Node State Tracking

| Node   | Arc SSH | SSH Key Auth  | <local-backup-admin> | WDAC Policy       | RBS Installed | Firewall Rules | Registered w/ CDM |
|--------|---------|---------------|----------|-------------------|---------------|----------------|-------------------|
| node01 | ✓       | ✓ (Key Vault) | ✓        | ✓ `<wdac-policy-id>` | ✓ CONNECTED   | ✓              | ✓                 |
| node02 | ✓       | ✓ (Key Vault) | ✓        | ✓ `<wdac-policy-id>` | ✓ CONNECTED   | ✓              | ✓                 |
| node03 | ✓       | ✓ (Key Vault) | ✓        | ✓ `<wdac-policy-id>` | ✓ CONNECTED   | ✓              | ✓                 |
| node04 | ✓       | ✓ (Key Vault) | ✓        | ✓ `<wdac-policy-id>` | ✓ CONNECTED   | ✓              | ✓                 |

> SSH public key deployed to `C:\ProgramData\ssh\administrators_authorized_keys` on
> all nodes (NOT `~/.ssh/authorized_keys` — wrong location for admin users on Windows
> OpenSSH, breaks ALL auth including password).

### Step 1 — Verify WDAC cmdlets available

```bash
az ssh arc --resource-group <resource-group> --name <node> \
  --local-user <service-account> --private-key-file <key-path> \
  -- -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  "powershell -Command \"Get-Command *AsWdac* -ErrorAction SilentlyContinue\""
```
**Expected:** `Enable-ASLocalWDACPolicy`, `Get-ASLocalWDACPolicyMode`,
`Add-ASWDACSupplementalPolicy` from `Microsoft.AS.Infra.Security.WDAC`

### Step 2 — Check current WDAC mode

```bash
az ssh arc ... "powershell -Command \"Get-ASLocalWDACPolicyMode\""
```
**Expected:** `2` (Enforced)

> Use `Get-ASLocalWDACPolicyMode` (per-node), NOT `Get-ASWDACPolicyMode` (cluster-wide
> — requires CredSSP which Arc SSH doesn't support).

### Step 3 — Switch to Audit Mode (THIS NODE ONLY)

```bash
az ssh arc ... "powershell -Command \"Enable-ASLocalWDACPolicy -Mode Audit; Get-ASLocalWDACPolicyMode\""
```
**Expected:** Returns `1`

> Use `Enable-ASLocalWDACPolicy` (per-node). `Enable-ASWDACPolicy` (cluster-wide)
> requires CredSSP and will fail via Arc SSH.

### Step 4 — Download RBS MSI directly from CDM

```bash
az ssh arc ... "powershell -Command \"[Net.ServicePointManager]::SecurityProtocol = \
  [Net.SecurityProtocolType]::Tls12; \
  \$null = New-Item -ItemType Directory -Force -Path 'C:\\tmp\\RbkUpgradeTmpDir'; \
  Invoke-WebRequest -Uri 'https://<cdm-hostname>.<domain>.com/connector/RubrikBackupService.zip' \
  -OutFile 'C:\\tmp\\RbkUpgradeTmpDir\\RubrikBackupService.zip' -UseBasicParsing; \
  Expand-Archive -Path 'C:\\tmp\\RbkUpgradeTmpDir\\RubrikBackupService.zip' \
  -DestinationPath 'C:\\tmp\\RbkUpgradeTmpDir' -Force; \
  Get-ChildItem 'C:\\tmp\\RbkUpgradeTmpDir'\""
```
**Expected:** `RubrikBackupService.msi` (~31.5 MB)

> **Do NOT pipe the MSI through Arc SSH** — tunnel is too slow (~40KB/s) for a 31.5 MB
> binary. Always have the node pull directly from CDM.

### Step 5 — Install RBS MSI (must be in Audit Mode)

```bash
az ssh arc ... "powershell -Command \"Start-Process msiexec \
  -ArgumentList '/i','C:\\tmp\\RbkUpgradeTmpDir\\RubrikBackupService.msi','/qn', \
  '/L*V','C:\\tmp\\rbs_install.log' -Wait; Start-Sleep 5; \
  Get-Service 'Rubrik Backup Service' -ErrorAction SilentlyContinue\""
```
**Expected:** `Status: Running`

### Step 6 — Deploy supplemental WDAC policy

Upload policy XML via stdin pipe (avoids Arc SSH throughput limits for small files):

```bash
cat "<local-repo-path>/RubrikKB/RBS_AL_Working_FilePath_Policy.xml" | \
  az ssh arc ... -- "powershell -Command \"\$content = [Console]::In.ReadToEnd(); \
  [System.IO.File]::WriteAllText('C:\\tmp\\RBS_AL_Working_FilePath_Policy.xml', \$content)\""
```

Deploy:
```bash
az ssh arc ... "powershell -Command \
  \"Add-ASWDACSupplementalPolicy -Path 'C:\\tmp\\RBS_AL_Working_FilePath_Policy.xml'\""
```
**Verify:** `citool --list-policies --json` — look for your Policy ID, `IsEnforced: True`

### Step 7 — Switch back to Enforced Mode

```bash
az ssh arc ... "powershell -Command \"Enable-ASLocalWDACPolicy -Mode Enforced; Get-ASLocalWDACPolicyMode\""
```
**Expected:** Returns `2`

### Step 8 — Restart RBS and verify processes

```bash
az ssh arc ... "powershell -Command \"Restart-Service 'Rubrik Backup Service'; \
  Start-Sleep 8; Get-Process -Name rba,rbs -ErrorAction SilentlyContinue\""
```
**Expected:** Both `rba` (port 12801) and `rbs` (port 12800) listed.
This is the Rubrik success signal.

### Step 9 — Open Rubrik firewall ports

> Disable any hookify firewall-block rule first. Re-enable immediately after.

CDM needs ports **12800 AND 12801**. Use the `/24` subnet — CDM connects from
per-node IPs, not just the VIP:

```bash
az ssh arc ... "powershell -Command \"
  New-NetFirewallRule -DisplayName 'Rubrik RBS Port 12800' -Direction Inbound \
    -Protocol TCP -LocalPort 12800 -RemoteAddress '<cdm-subnet>/24' -Action Allow -Profile Any;
  New-NetFirewallRule -DisplayName 'Rubrik RBS Port 12801' -Direction Inbound \
    -Protocol TCP -LocalPort 12801 -RemoteAddress '<cdm-subnet>/24' -Action Allow -Profile Any;
  Write-Host 'Rules added'\""
```

### Step 10 — Register host with Rubrik CDM

```powershell
# Get token — use host-registration service account, NOT main API credentials
$creds = Get-Content "RubrikKB/Host registration User.json" | ConvertFrom-Json
$tokenBody = @{ client_id = $creds.client_id; client_secret = $creds.client_secret } | ConvertTo-Json
$TOKEN = (Invoke-RestMethod -Method POST -Uri $creds.access_token_uri `
  -Headers @{'Content-Type'='application/json'} -Body $tokenBody).access_token

# Register host
$mutation = @{
    query = 'mutation BulkRegisterHost($input: BulkRegisterHostInput!) {
               bulkRegisterHost(input: $input) { data { hostSummary { id name } } } }'
    variables = @{
        input = @{
            clusterUuid = '<cdm-cluster-uuid>'
            hosts = @(@{ hostname = '<nodename>'; hasAgent = $true })
        }
    }
} | ConvertTo-Json -Depth 10

Invoke-RestMethod -Method POST `
  -Uri 'https://<your-rubrik-cdm-hostname>.rubrik.com/api/graphql' `
  -Headers @{'Authorization'="Bearer $TOKEN"; 'Content-Type'='application/json'} `
  -Body $mutation
```
**Expected:** Returns `{ id: "...", name: "<nodename>" }`

**If you get `RBK20700002 timed out`:** Firewall ports not open yet (Step 9 not done
or wrong IPs).

### Step 11 — Verify connected in RSC

```powershell
$q = @{ query = '{ physicalHosts(hostRoot: WINDOWS_HOST_ROOT,
  filter: [{field: NAME, texts: ["<nodename>"]}]) {
    nodes { id name connectionStatus { connectivity } rbsUpgradeStatus }
  } }' } | ConvertTo-Json
```
**Expected:** `connectivity: CONNECTED`, `rbsUpgradeStatus: UPGRADED`

---

## Rubrik RSC GraphQL — Validated Patterns

```graphql
# List all clusters
{ allClusterConnection { nodes { id name } } }

# Check host status (hostRoot required — use WINDOWS_HOST_ROOT for HCI nodes)
{ physicalHosts(hostRoot: WINDOWS_HOST_ROOT, filter: [{field: NAME, texts: ["<hostname>"]}]) {
    nodes { id name osType connectionStatus { connectivity } rbsUpgradeStatus
            primaryClusterLocation { name } }
  }
}

# Register host
mutation BulkRegisterHost($input: BulkRegisterHostInput!) {
  bulkRegisterHost(input: $input) { data { hostSummary { id name } } }
}
```

**Known invalid patterns — these will fail:**
- `hostRoot: PHYSICAL_HOST_ROOT` → use `WINDOWS_HOST_ROOT`
- `filter: [{field: HOSTNAME, ...}]` → use `field: NAME`
- `PhysicalHost.agentStatus` → use `connectionStatus { connectivity }`
- `PhysicalHost.operatingSystemType` → use `osType`
- `cluster(id: ...)` → use `cluster(clusterUuid: ...)`

**GraphQL union type gotcha:** Rubrik uses polymorphic union types. Always use inline
fragments for `SlaDomain`:
```graphql
... on GlobalSlaReply { name, description }
... on ClusterSlaDomain { name, fid }
```
Bare field queries on the base type will fail.

---

## Rubrik API Authentication

No static API key. Uses OAuth2 client_credentials flow:

1. Retrieve `client_id` + `client_secret` from Azure Key Vault (`<api-keyvault-name>`)
2. POST to `https://<your-rubrik-cdm-hostname>.rubrik.com/api/client_token`
3. Use returned Bearer token for GraphQL queries

---

## Shell & PowerShell

- **Always use `pwsh` (PowerShell 7)**, not `powershell` (5.1). PS 5.1 from Git Bash
  has `Microsoft.PowerShell.Security` module loading failures (`ConvertTo-SecureString`
  unavailable).
- Azure CLI commands work from Git Bash directly.
- For remote node work (non-interactive, key auth):
  ```bash
  az ssh arc --resource-group <resource-group> --name <node> \
    --local-user <service-account> --private-key-file <path-to-key> \
    -- -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
    "powershell -Command <cmd>"
  ```

---

## Key Vaults — Authoritative Credential Source

> **Give AI links to credentials, not the credentials themselves.**
> AI generates commands that reference Key Vault at runtime. It sees the pattern,
> not the value.

Two distinct vaults — different purposes, don't confuse them:

**`<api-keyvault-name>`** — Backup agent API credentials:
- `rubrik-client-id` — OAuth2 client ID
- `rubrik-client-secret` — OAuth2 client secret

**`<node-keyvault-name>`** — Node-level secrets (all nodes):
- `<domain-service-account>-password` — Domain service account password
- `<local-backup-admin>-password` — Local <local-backup-admin> backup account password
- `ssh-public-key` — ed25519 public key (deployed to all nodes)
- `ssh-private-key` — ed25519 private key (works for all nodes + both accounts)

---

## <local-backup-admin> Backup Account

All nodes have a local `<local-backup-admin>` account (member of Administrators) as a backup
access path if the domain account has issues.

- Password stored in Key Vault as `<local-backup-admin>-password`
- SSH key auth works with the same key pair as the domain account
- Connection: `az ssh arc ... --local-user <local-backup-admin> --private-key-file <key-from-keyvault>`
- **Created with `New-LocalUser`** (NOT `net user` — `net user` prompts interactively
  for passwords >14 chars, blocks non-interactive sessions)

---

## Known Issues & Gotchas

1. **Arc Run Commands via CLI are unreliable** — REST API returns exit code 0 with no
   output even when commands never execute. Do NOT rely on Arc Run Commands for
   recovery or automation. Use Arc SSH.

2. **SSH key location for admin users:** Keys MUST go in
   `C:\ProgramData\ssh\administrators_authorized_keys` with ACL
   `SYSTEM:(F)` + `BUILTIN\Administrators:(F)`, inheritance removed.
   Using `~\.ssh\authorized_keys` for admin users breaks ALL auth including password.
   OpenSSH on Windows evaluates `administrators_authorized_keys` first — a bad ACL
   on that file causes sshd to reject all connections.

3. **SSH key deployment via WinRM:** Use `[System.IO.File]::WriteAllText()`, NOT
   `Set-Content`. WinRM wraps long strings based on remote console width. An SSH
   public key (~400 chars) split across two lines is an invalid SSH key.

4. **WinRM between cluster nodes — no credentials:** `Invoke-Command -ComputerName
   <node> -ScriptBlock { ... }` works without `-Credential` when using a domain
   account on the same subnet. Passing `-Credential` explicitly causes Access Denied
   (double-hop Kerberos delegation issue).

5. **`--local-user` flag is misleading:** `az ssh arc --local-user` means "use
   password/key auth instead of AAD auth", NOT that the account must be a local
   Windows account. Domain accounts work fine with `--local-user`.

6. **Arc SSH 503 error = IPv6 problem:** Arc SSH proxy connects via IPv6 loopback
   `[::1]:22`. If sshd is restricted to IPv4 (`ListenAddress 127.0.0.1`), Arc SSH
   returns 503. Solution: remove the `ListenAddress` restriction entirely.

7. **WDAC per-node vs cluster-wide cmdlets:**
   - `Get-ASLocalWDACPolicyMode` — per-node, works over Arc SSH ✓
   - `Get-ASWDACPolicyMode` — cluster-wide, requires CredSSP, fails over Arc SSH ✗

8. **`net user` interactive prompt:** Creating accounts with passwords >14 characters
   using `net user` produces a "Do you want to continue?" prompt that blocks
   non-interactive sessions. Use `New-LocalUser` with `ConvertTo-SecureString`.

9. **base64 chunking for file transfer:** When using Arc SSH to write files, large
   content piped through the tunnel may need chunking. For small files (<10KB),
   `[System.IO.File]::WriteAllText()` via stdin pipe is reliable. For larger files,
   have the node pull directly from a network source.

10. **2026-03-13 Incident (the founding incident):** An AI session modified
    `sshd_config` on a node, setting `ListenAddress 127.0.0.1` only. This broke Arc
    SSH because the Arc proxy connects via IPv6 loopback `[::1]:22`, not IPv4.
    Result: 503 error, complete lockout of production infrastructure.
    Recovery: WinRM lateral from a sibling node (no `-Credential` flag).
    Full RCA: `docs/rca-2026-03-13-sshd-lockout.md`
    **The HARD RULES above exist because of this incident.**

---

## Rollout Gate Checklist

Before declaring a node complete, verify all items:

- [ ] Arc SSH working with key auth (key retrieved from Key Vault)
- [ ] <local-backup-admin> backup account created (password in Key Vault)
- [ ] SSH public key in `administrators_authorized_keys` with correct ACL
- [ ] RBS MSI installed
- [ ] WDAC supplemental policy deployed and verified
- [ ] WDAC back in Enforced mode
- [ ] RBS service running and healthy (`rba` + `rbs` processes visible)
- [ ] Firewall ports open from CDM subnet (both agent ports)
- [ ] Registered with Rubrik CDM, status CONNECTED
- [ ] Verified in RSC: `connectivity: CONNECTED`, `rbsUpgradeStatus: UPGRADED`

**Do not proceed to the next node until all items are checked.**

---

## The Two-Tier Governance Architecture

This file is the **project-local layer** of a two-tier AI governance framework:

```
~/.claude/CLAUDE.md          ← Global layer: 8 CORE RULES, load on every session
                                              universal production safety rules
                                              derived from the 2026-03-13 incident

./CLAUDE.md (this file)      ← Project layer: environment-specific constraints,
                                              procedure documentation, known issues,
                                              node state tracking
```

The global layer loads automatically before every Claude Code session.
The project layer adds environment-specific context on top.

Neither layer overrides the other — they compound.

This is policy-as-code for AI agents. Every rule has a parent failure.
That's the only way governance frameworks actually work.

---

*AWACS LLC — awacs.ai*
*Sanitized for public release. Employer-specific details removed.*
*Original deployment: Azure Local cluster, Western Europe, March 2026.*
