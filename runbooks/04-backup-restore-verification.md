# Runbook 04: Azure Backup Job Failure & Restore Verification

## Symptom & Impact
- Scheduled **Azure Backup** job for a VM reports `Failed` or `Completed with warnings`, **or** a periodic restore drill is required to verify **RPO / RTO** readiness.
- Impact: potential data-loss exposure if consecutive backup jobs fail unnoticed.

## Diagnostic Commands (Read-Only First)

Replace `demo-rg`, `demo-vault`, and `demo-vm` with your values.

### 1. List Recent Backup Jobs & Status
```bash
az backup job list \
  --resource-group demo-rg \
  --vault-name demo-vault \
  --query "[].{Item:properties.entityFriendlyName, Op:properties.operation, Status:properties.status, Start:properties.startTime, Duration:properties.duration}" \
  -o table
```

### 2. Inspect a Failed Job's Error Details
```bash
az backup job show \
  --resource-group demo-rg \
  --vault-name demo-vault \
  --name "<job-id>" \
  --query "{Status:properties.status, Error:properties.errorDetails}" \
  -o jsonc
```

### 3. Check Backup Item Protection & VM Agent Status
```bash
az backup item list \
  --resource-group demo-rg \
  --vault-name demo-vault \
  --backup-management-type AzureIaasVM \
  --query "[].{VM:properties.friendlyName, Protection:properties.protectionStatus, Health:properties.healthStatus, LastBackup:properties.lastBackupTime}" \
  -o table

az vm get-instance-view \
  --resource-group demo-rg \
  --name demo-vm \
  --query "instanceView.vmAgent" \
  -o jsonc
```

### 4. List Available Recovery Points
```bash
az backup recoverypoint list \
  --resource-group demo-rg \
  --vault-name demo-vault \
  --container-name "iaasvmcontainerv2;demo-rg;demo-vm" \
  --item-name "vm;iaasvmcontainerv2;demo-rg;demo-vm" \
  --backup-management-type AzureIaasVM \
  --query "[].{Name:name, Time:properties.recoveryPointTime, Type:properties.recoveryPointType}" \
  -o table
```

## Common Backup Failure Causes & Resolutions

| Root Cause | Typical Error / Signal | Resolution |
|------------|------------------------|------------|
| **VM Agent not ready / outdated** | `UserErrorVmProvisioningStateFailed` or agent `Not Ready` | Restart `waagent` (Linux) / `WindowsAzureGuestAgent` (Windows), verify outbound access to Azure endpoints |
| **VM stopped/deallocated unexpectedly** | Extension timeout / snapshot warning | Confirm expected power state; Azure Backup still supports offline snapshots once agent state is healthy |
| **Concurrent snapshot / disk change** | Another backup or snapshot ran at the same time | Stagger backup policy window away from third-party snapshot jobs |
| **Low free disk space for VSS (Windows)** | `SnapshotFailed` / VSS writer error | Free space on OS/system volumes and verify `vssadmin list writers` shows `Stable` |
| **NSG / proxy blocking backup endpoints** | Extension cannot communicate with vault | Allow required Azure Backup / Storage service tags (`AzureBackup`, `Storage`) |

## Restore Verification Drill Checklist (Isolated Test)

> Always restore drills to an **isolated test resource group / VNet** — never overwrite the production VM during testing.

- [ ] Confirm latest recovery point timestamp meets target **RPO** (Recovery Point Objective).
- [ ] Record drill **start time** (`T0`) before initiating restore.
- [ ] Restore disk(s) or VM to an isolated **test VNet** (no route to production, avoid IP conflicts).
- [ ] Verify VM boots cleanly (Boot Diagnostics screenshot + login).
- [ ] Run application/data sanity check (files, DB consistency, or service status).
- [ ] Record drill **completion time** (`T1`) and compare `T1 - T0` against target **RTO**.
- [ ] **Cleanup:** delete the temporary test VM, NIC, public IP, and restored disks so no extra billing remains.

## Prevention
- Configure **Azure Monitor Alerts for Azure Backup** (notify on any `Failed` job or missed backup within 24 hours).
- Schedule quarterly restore drills and store results with RPO/RTO metrics.
- Apply a **Resource Lock (`CanNotDelete`)** on production Recovery Services vaults (after validating retention/immutability policies).
