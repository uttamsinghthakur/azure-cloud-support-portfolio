# Azure Cloud Support Portfolio

Practical troubleshooting runbooks, incident triage workflows, and documentation templates focused on **Microsoft Azure Cloud Support & Technical Support** roles.

> **Profile:** Uttam Singh Thakur · `2+ yrs Cloud Administration` · `AZ-900 Certified` · `Studying for AZ-104`  
> **Safety Note:** All resource names, IPs, subscription IDs, and outputs in these runbooks are sanitized placeholders (`demo-rg`, `<subscription-id>`, etc.). Never commit real credentials, keys, or customer tenant IDs.

## Core Support Methodology

Every runbook follows a consistent ticket-handling workflow:

```mermaid
flowchart LR
    A["Symptom & Impact"] --> B["Read-Only Triage"]
    B --> C["Isolate Layer (Identity / Network / Compute / Storage)"]
    C --> D["Root Cause"]
    D --> E["Minimal Safe Fix"]
    E --> F["Verify & Prevent"]
```

## Troubleshooting Runbooks

| # | Runbook | Scenario | Key Tools & Services |
|---|---------|----------|----------------------|
| 01 | [VM Connectivity Failure](runbooks/01-vm-connectivity-failure.md) | Cannot SSH (22) or RDP (3389) into an Azure VM | Azure CLI, NSG Flow / Effective Rules, Boot Diagnostics, Serial Console, OS Firewall |
| 02 | [Storage / RBAC Access Denied (403)](runbooks/02-storage-rbac-access-denied.md) | `AuthorizationPermissionMismatch` or firewall `403` on Azure Storage | Entra ID / RBAC, Storage Firewall, Private Endpoints, Azure CLI |
| 03 | [VM High CPU & Disk Pressure](runbooks/03-vm-high-cpu-disk-incident.md) | Sluggish app, alerts firing, or full OS/data disk on a VM | Azure Monitor Metrics, Log Analytics (KQL), Linux/Windows CLI |
| 04 | [Azure Backup & Restore Verification](runbooks/04-backup-restore-verification.md) | Failed backup job triage and periodic restore drill (RPO/RTO) | Recovery Services Vault, Azure Backup, Restore Validation Checklist |

## Templates

- [Incident Report & RCA Template](templates/incident-report-template.md) — reusable structure for documenting real tickets, escalations, and post-incident reviews.

## Companion Repositories

- **[azure-admin-labs](https://github.com/uttamsinghthakur/azure-admin-labs)** — hands-on Azure CLI labs (Resource Groups, VNets, VMs, Storage, RBAC) with verification and cleanup steps
- **[it-support-toolkit](https://github.com/uttamsinghthakur/it-support-toolkit)** — read-only PowerShell and Bash diagnostic scripts for support tickets
- **[azure-cli-cheatsheet](https://github.com/uttamsinghthakur/azure-cli-cheatsheet)** — everyday Azure CLI reference commands
- **[Azure-Infrastructure-Automation-using-Terraform](https://github.com/uttamsinghthakur/Azure-Infrastructure-Automation-using-Terraform)** — starter Terraform setup for Azure networking

## Connect

- **GitHub Profile:** [github.com/uttamsinghthakur](https://github.com/uttamsinghthakur)
- **Portfolio Site:** [uttamsinghthakur.github.io](https://uttamsinghthakur.github.io)
- **LinkedIn:** [linkedin.com/in/uttamsinghthakur](https://linkedin.com/in/uttamsinghthakur)
