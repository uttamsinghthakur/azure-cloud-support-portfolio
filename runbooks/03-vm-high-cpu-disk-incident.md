# Runbook 03: Azure VM High CPU & Disk Pressure

## Symptom & Impact
- Alerts trigger for **Percentage CPU > 85%**, **Available Memory low**, or **OS / Data disk usage > 85–90%**.
- Symptoms include slow SSH/RDP login, HTTP 5xx / timeouts from hosted apps, or failed software/patch updates.
- Clarify first: **short spike vs. sustained saturation**, **single VM vs. entire tier**, and whether a **deployment, backup, or antivirus scan** just ran.

## Diagnostic Commands

### 1. Check Azure Platform Metrics (No Guest Login Required)
```bash
VM_ID=$(az vm show -g demo-rg -n demo-vm --query id -o tsv)

az monitor metrics list \
  --resource "$VM_ID" \
  --metric "Percentage CPU" "Available Memory Bytes" "OS Disk Queue Depth" \
  --interval PT5M \
  --aggregation Average \
  -o table
```

> **Burstable B-series tip:** If this is a `Standard_B*` VM, also check `CPU Credits Remaining`. Exhausted credits throttle performance even when total demand looks moderate.

### 2. Query Trends in Log Analytics (KQL)
If the VM sends performance counters via Azure Monitor Agent (`Perf` table):

```kusto
// Top CPU intervals in the last 6 hours
Perf
| where TimeGenerated > ago(6h)
| where Computer has "demo-vm"
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| summarize AvgCPU = round(avg(CounterValue), 1), MaxCPU = round(max(CounterValue), 1) by bin(TimeGenerated, 15m)
| order by TimeGenerated desc
```

```kusto
// Free disk space percentage
Perf
| where TimeGenerated > ago(1h)
| where Computer has "demo-vm"
| where ObjectName == "LogicalDisk" and CounterName == "% Free Space"
| summarize AvgFreePct = round(avg(CounterValue), 1) by InstanceName
| order by AvgFreePct asc
```

### 3. In-Guest Triage (Read-Only)
Linux (via SSH or `az vm run-command invoke`):
```bash
uptime
ps aux --sort=-%cpu | head -n 10
ps aux --sort=-%mem | head -n 10
df -hT
sudo du -xhd1 /var 2>/dev/null | sort -h | tail -n 10
free -h
```

Windows (PowerShell):
```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Name, Id, CPU, WorkingSet64
Get-Volume | Where-Object DriveLetter | Select-Object DriveLetter, FileSystemLabel,
  @{N="SizeGB";E={[math]::Round($_.Size/1GB,1)}},
  @{N="FreeGB";E={[math]::Round($_.SizeRemaining/1GB,1)}}
```

## Common Root Causes & Safe Resolutions

| Root Cause | Resolution |
|------------|------------|
| **Runaway app process or loop** | Capture PID/logs/dump for the owning team before restarting the service; restart only the affected service when approved |
| **Log files / temp dumps filling disk** | Truncate/rotate approved log paths, verify log rotation (`logrotate` / IIS log cleanup) is configured |
| **Windows Update / AV / backup overlap** | Check `WindowsUpdate.log`, Defender schedule, or Azure Backup snapshot window; stagger maintenance windows |
| **B-series CPU credits depleted** | Move sustained workloads to a non-burstable SKU (e.g., `Dsv5` / `Esv5` series) after cost approval |
| **Genuine organic growth** | Right-size VM SKU or expand data disk + extend OS partition (after taking a **disk snapshot** first) |

> **Safety reminder:** Never delete unknown files under `/var/lib`, `C:\Windows`, or database directories just to free space. Confirm ownership and take a snapshot before resizing or running destructive cleanup.

## Verification
1. Re-check `Percentage CPU`, free memory, and `df -h` / `Get-Volume` after remediation.
2. Confirm the hosted application responds normally and alert state transitions back to **Resolved**.
3. Record peak values, root process, and exact timestamps in the ticket.

## Prevention
- Configure **Azure Monitor Alerts** at warning (**80%**) and critical (**90%**) thresholds for CPU, memory, and disk free space.
- Enforce automated log retention / rotation.
- Review monthly VM Advisor right-sizing recommendations.
