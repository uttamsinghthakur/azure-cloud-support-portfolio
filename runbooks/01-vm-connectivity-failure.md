# Runbook 01: Azure VM Connectivity Failure (SSH / RDP)

## Symptom & Impact
- Users or admins cannot connect to an Azure VM over **SSH (TCP 22)** or **RDP (TCP 3389)**.
- Typical errors: `Connection timed out`, `Connection refused`, or `Remote Desktop can't connect to the remote computer`.
- Clarify scope first: **single user vs. all users**, **public IP vs. private VPN/Bastion**, and **whether this VM ever worked before** (or changed recently).

## Triage Flow

```mermaid
flowchart TD
    A["Cannot SSH / RDP"] --> B{"VM Power State = Running?"}
    B -- No --> B1["Check Activity Log; start VM or check resize/platform issue"]
    B -- Yes --> C{"Boot Diagnostics / Resource Health OK?"}
    C -- No --> C1["Inspect screenshot & Serial Console for OS boot/panic"]
    C -- Yes --> D{"NSG & Effective Routes Allow Port 22/3389?"}
    D -- No --> D1["Fix NSG rule (subnet + NIC) or UDR"]
    D -- Yes --> E{"OS Service Listening & Firewall Open?"}
    E -- No --> E1["Restart sshd/TermService & fix ufw/firewalld/Windows Firewall"]
    E -- Yes --> F["Check client network, ISP, VPN, proxy, or JIT access"]
```

## Diagnostic Commands (Read-Only First)

Replace placeholders (`demo-rg`, `demo-vm`, `demo-nic`) with your resource names.

### 1. Check VM Power State, Provisioning State & Health
```bash
az vm get-instance-view \
  --resource-group demo-rg \
  --name demo-vm \
  --query "{Power:instanceView.statuses[?starts_with(code,'PowerState/')].displayStatus|[0], Provisioning:provisioningState, Agent:instanceView.vmAgent.statuses[0].displayStatus}" \
  -o table
```

### 2. Inspect Recent Changes (Activity Log)
```bash
az monitor activity-log list \
  --resource-group demo-rg \
  --offset 24h \
  --query "[?status.value=='Succeeded' || status.value=='Failed'].{Time:eventTimestamp, Op:operationName.localizedValue, Status:status.value, Caller:caller}" \
  -o table
```

### 3. Check Effective NSG Rules & Routes on the NIC
> Remember: **both** the subnet NSG and the NIC NSG are evaluated for inbound traffic.

```bash
az network nic list-effective-nsg \
  --resource-group demo-rg \
  --name demo-nic \
  -o table

az network nic show-effective-route-table \
  --resource-group demo-rg \
  --name demo-nic \
  -o table
```

### 4. Test Network Path with Network Watcher (Optional)
```bash
az network watcher test-ip-flow \
  --resource-group demo-rg \
  --vm demo-vm \
  --direction Inbound \
  --protocol TCP \
  --local 10.0.1.4:22 \
  --remote <client-public-ip>:50000
```

### 5. Inside the OS (via Serial Console or Run Command)
Linux:
```bash
sudo systemctl status ssh --no-pager
sudo ss -tlnp | grep :22
sudo ufw status verbose
```

Windows (PowerShell):
```powershell
Get-Service TermService
Test-NetConnection -ComputerName localhost -Port 3389
Get-NetFirewallRule -DisplayGroup "Remote Desktop" | Select-Object Name, Enabled, Direction, Action
```

## Common Root Causes & Resolutions

| Root Cause | Typical Signal | Resolution |
|------------|----------------|------------|
| **VM stopped / deallocated** | `PowerState/deallocated` | Confirm change approval, start VM (`az vm start`), check auto-shutdown schedule |
| **Missing/blocked NSG rule** | Timeout; `test-ip-flow` returns `AccessDenied` | Allow TCP `22`/`3389` from the **specific admin IP / Azure Bastion**, never `0.0.0.0/0` in production |
| **Asymmetric routing / UDR** | Effective routes send `0.0.0.0/0` to NVA or dropped next hop | Fix route table or allow return path on the NVA/firewall |
| **OS firewall or stopped service** | Port reachable via NSG, `Connection refused` or reset | Use **Run Command** or **Serial Console** to restart `sshd`/`TermService` or fix firewall rules |
| **DHCP / ephemeral public IP changed** | Worked previously, broke after stop/deallocate | Check current public IP or move to **Static** SKU / Bastion |
| **Just-in-Time (JIT) access expired** | Worked earlier, deny rule re-applied | Re-request JIT access through Microsoft Defender for Cloud |

## Verification
1. Re-run `test-ip-flow` (if Network Watcher is enabled) and confirm `AccessAllowed`.
2. Verify admin SSH/RDP login succeeds from the authorized source IP.
3. Confirm no unintended inbound rules (like `Any` / `0.0.0.0/0`) remain open.

## Prevention
- Prefer **Azure Bastion**, **VPN**, or **Just-in-Time (JIT) VM access** over public SSH/RDP.
- Enable **Boot Diagnostics** (managed storage) on every VM so screenshots and Serial Console are ready before an incident.
- Tag VMs with auto-shutdown schedules and document baseline NSG rules.
