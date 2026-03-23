# Post-Install Cleanup

**Date:** 2026-03-22
**Phase:** RBS deployment complete, restore testing validated, observability stack deployed.
**Purpose:** Remove adhoc scripts, failed experiments, scaffolding docs, and temp artifacts accumulated during the deployment project.

---

## Files Removed from Repository

### Adhoc Scripts (32 files)

| # | File | Reason |
|---|------|--------|
| 1 | `scripts/01-lock-sshd-localhost.ps1` | **DANGEROUS** — caused the 2026-03-13 sshd lockout incident |
| 2 | `scripts/setup-node061.ps1` | One-time node setup, superseded by `docs/arc-ssh-node-setup-runbook.md` |
| 3 | `scripts/test-run-command-061.ps1` | Adhoc Az.ConnectedMachine test (deprecated approach) |
| 4 | `scripts/run-enable-ssh-062.ps1` | One-time Az.ConnectedMachine call |
| 5 | `scripts/02-configure-remaining-nodes.ps1` | One-time WinRM multi-node setup |
| 6 | `scripts/rubrik-events-30m.ps1` | Adhoc Rubrik event query |
| 7 | `scripts/rubrik-hyperv-discovery.ps1` | Adhoc Rubrik discovery script |
| 8 | `scripts/rubrik-hyperv-details.ps1` | Adhoc Rubrik detail query |
| 9 | `scripts/rubrik-full-inventory.ps1` | Adhoc Rubrik inventory dump |
| 10 | `scripts/step31_testlinux1.ps1` | Failed Linux VM deployment experiment |
| 11 | `scripts/step31_testlinux2.ps1` | Failed Linux VM deployment experiment |
| 12 | `scripts/step31_testlinux3.ps1` | Failed Linux VM deployment experiment |
| 13 | `scripts/step32_testlinux1.ps1` | Failed Linux VM deployment experiment |
| 14 | `scripts/step32_testlinux2.ps1` | Failed Linux VM deployment experiment |
| 15 | `scripts/step32_testlinux3.ps1` | Failed Linux VM deployment experiment |
| 16 | `scripts/step33_all.ps1` | Failed Linux VM deployment experiment |
| 17 | `scripts/step34_heartbeat.ps1` | Failed Linux VM deployment experiment |
| 18 | `scripts/step35_getips.ps1` | Failed Linux VM deployment experiment |
| 19 | `scripts/step35_getips_v2.ps1` | Failed Linux VM deployment experiment |
| 20 | `scripts/step35_retry.ps1` | Failed Linux VM deployment experiment |
| 21 | `scripts/step36_ssh_verify.ps1` | Failed Linux VM deployment experiment |
| 22 | `scripts/step36_simple.ps1` | Failed Linux VM deployment experiment |
| 23 | `scripts/step36_ssh_wait.ps1` | Failed Linux VM deployment experiment |
| 24 | `scripts/build_seed_isos_local.ps1` | ISO builder for failed Linux VM experiment |
| 25 | `scripts/build_seed_isos_pure_ps.ps1` | ISO builder for failed Linux VM experiment |
| 26 | `scripts/build_seed_isos_v3.ps1` | ISO builder for failed Linux VM experiment |
| 27 | `scripts/encode_v3_isos.ps1` | ISO encoding for failed Linux VM experiment |
| 28 | `scripts/check_vmnet.ps1` | Adhoc VM network check |
| 29 | `scripts/check_state.ps1` | Adhoc state check |
| 30 | `scripts/askpass.cmd` | SSH askpass helper |
| 31 | `scripts/commadn1` | Accidental typo file |
| 32 | `scripts/validation-logger.psm1` | Validation module (unused by kept scripts) |

### Root Scaffolding Files (4 files)

| # | File | Reason |
|---|------|--------|
| 1 | `AI-ASSISTED-DEPLOYMENT-STORY.md` | Draft story, outdated ("In Progress"), superseded by `daily-captures/` and `README.md` |
| 2 | `AZURE-LOCAL-CLUSTER-DETAILS-OCR.md` | Early OCR with incorrect values (wrong RG name, wrong cluster name) |
| 3 | `ENV-POPULATION-STATUS.md` | Status tracker stuck at 60%, env has been 100% complete since 2026-03-11 |
| 4 | `SETUP-SERVICE-PRINCIPAL.md` | Setup guide, superseded by `README.md` + `.env.azurelocalPL2.template` |

### Log Artifacts (18 items)

| # | File | Reason |
|---|------|--------|
| 1-3 | `logs/TestLinux{1,2,3}-seed.iso` | Seed ISOs from failed Linux VM experiment |
| 4-6 | `logs/v2-TestLinux{1,2,3}-seed.iso` | v2 seed ISOs from failed Linux VM experiment |
| 7-9 | `logs/v2-TestLinux{1,2,3}-seed.iso.b64` | Base64-encoded v2 ISOs |
| 10-12 | `logs/v3-TestLinux{1,2,3}-seed.iso` | v3 seed ISOs from failed Linux VM experiment |
| 13-15 | `logs/v3-TestLinux{1,2,3}-seed.iso.b64` | Base64-encoded v3 ISOs |
| 16 | `logs/rubrik-inventory-20260316-164745.txt` | One-time inventory dump |
| 17 | `logs/Rubrik_AZLocal_validation_log/` | Validation checkpoint directory |
| 18 | `CREDENTIAL_AUDIT_REPORT.md` | Contains secrets for remediation context (gitignored, deleted from disk) |

---

## Azure Resources to Delete Manually

These resources were created during testing and should be removed now that the deployment project is complete:

- [ ] **WinSrv1** — HCI VM in `<resource-group>` (IP: <test-vm-ip>, Windows Server 2022 Datacenter)
  - Delete via Azure Portal or `az stack-hci-vm delete`
- [ ] **Rubrik snapshot ec5be3af** — On-demand snapshot of WinSrv1 on `<cdm-appliance>` CDM
  - Delete via RSC portal or GraphQL mutation
- [x] **Container `hci-images`** in storage account `<cluster-witness-storage-account>` (`<resource-group>`)
  - Contains: `ubuntu2204-generic.vhd` (1.77 GB, uploaded 2026-03-17 for failed Linux VM experiment)
  - **Delete the container only, NOT the storage account** — `<cluster-witness-storage-account>` is the cluster witness storage (required for quorum)
  - Command: `az storage container delete --account-name <cluster-witness-storage-account> --name hci-images`

---

## What Was Kept

### Scripts (4 — official workflow)
- `scripts/rubrik-monitor.ps1` — Production Rubrik API monitoring
- `scripts/check-snapshot-status.ps1` — Snapshot status queries (Key Vault auth)
- `scripts/query-winsrv1.ps1` — VM discovery queries (Key Vault auth)
- `scripts/snapshot-winsrv1.ps1` — On-demand snapshot operations (Key Vault auth)

### Infrastructure as Code
- `infra/` — Complete Bicep stack (LAW, DCR, AMA, alerts, workbook, dashboard)

### Documentation
- `README.md` — Project overview, architecture diagram, setup, sample prompts
- `CLAUDE.md` — Claude Code project instructions and safety rules
- `docs/` — Runbooks and RCA documents
- `RubrikKB/` — Knowledge base, GraphQL patterns, WDAC policy, session checkpoints
- `daily-captures/` — Session documentation and methodology

### Azure Resources (production — keep)
- Log Analytics Workspace + DCR + AMA extensions + DCR associations
- 4 alert rules (heartbeat, CPU, disk, memory) + action group
- Azure Workbook + Portal Dashboard
- RBS on all 4 nodes + WDAC policies + firewall rules + <local-backup-admin> accounts
