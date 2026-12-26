# Runbook 02: Azure Storage / RBAC Access Denied (HTTP 403)

## Symptom & Impact
- Applications, Azure CLI scripts, or portal users receive **HTTP 403 Forbidden** when reading, listing, or uploading blobs/files.
- Common error codes:
  - `AuthorizationPermissionMismatch` — identity authenticated, lacks RBAC data-plane role.
  - `AuthorizationFailure` — blocked by **Storage Firewall / Virtual Network rules**, or **Shared Key** disabled.
  - `KeyBasedAuthenticationNotPermitted` — client tried account key/SAS when key-based auth is disabled by policy.
  - `PublicAccessNotPermitted` — anonymous access attempted when blob public access is disabled.

## Quick Decision Table

| Error Code | Layer to Check First |
|------------|----------------------|
| `AuthorizationPermissionMismatch` | Entra ID **RBAC data-plane role** (e.g., *Storage Blob Data Reader/Contributor*) |
| `AuthorizationFailure` | **Storage Firewall / Selected Networks / Private Endpoint** or client source IP |
| `KeyBasedAuthenticationNotPermitted` | Switch client to **Entra ID (`--auth-mode login`)** / Managed Identity |
| `AuthenticationFailed` | Expired SAS token, clock skew, wrong tenant, or rotated storage key |

## Diagnostic Commands (Read-Only First)

Replace `demo-rg`, `demostorageacct`, and `<principal-object-id>` with your values.

### 1. Inspect Storage Account Security & Network Settings
```bash
az storage account show \
  --resource-group demo-rg \
  --name demostorageacct \
  --query "{AllowSharedKey:allowSharedKeyAccess, PublicBlob:allowBlobPublicAccess, DefaultAction:networkRuleSet.defaultAction, PublicNet:publicNetworkAccess, TlsMin:minimumTlsVersion}" \
  -o table
```

### 2. List Allowed IPs and Virtual Network Rules
```bash
az storage account network-rule list \
  --resource-group demo-rg \
  --account-name demostorageacct \
  -o table
```

### 3. Check RBAC Role Assignments on the Storage Account
> Note: Management-plane roles like **Contributor** or **Reader** do **not** grant data-plane access to blobs or queues. Data-plane roles (`Storage Blob Data Reader`, `Storage Blob Data Contributor`, etc.) are required.

```bash
STORAGE_ID=$(az storage account show -g demo-rg -n demostorageacct --query id -o tsv)

az role assignment list \
  --scope "$STORAGE_ID" \
  --include-inherited \
  --query "[].{Principal:principalName, Type:principalType, Role:roleDefinitionName, Scope:scope}" \
  -o table
```

### 4. Reproduce with Explicit Auth Mode (Safe Read-Only Test)
```bash
az storage container list \
  --account-name demostorageacct \
  --auth-mode login \
  -o table
```

### 5. Check Conditional Access / Propagation (If Recently Assigned)
- Newly assigned Azure RBAC roles can take **up to a few minutes (occasionally ~10 min)** to propagate.
- In Azure CLI, clear cached tokens if testing right after a role change:
  ```bash
  az account clear
  az login
  ```

## Common Root Causes & Resolutions

| Root Cause | Resolution |
|------------|------------|
| User/MI only has `Reader` or `Contributor` | Assign least-privilege **data-plane** role (`Storage Blob Data Reader` for read-only, `Storage Blob Data Contributor` for read/write) scoped to the **container or storage account** |
| Client IP missing from `Selected networks` | Add the approved static egress IP / VNet subnet service endpoint, or route traffic via **Private Endpoint** |
| Shared key disabled by Azure Policy | Migrate client/app to **Entra ID / Managed Identity** instead of weakening policy |
| Expired or wrong-permission SAS | Re-issue a short-lived, minimum-scope SAS (or prefer User Delegation SAS with Entra ID) |
| Wrong subscription / tenant in CLI | Verify active context with `az account show` |

## Verification
1. Re-run the read-only list/download command using `--auth-mode login` (or the app's Managed Identity).
2. Confirm the operation returns HTTP 200 without granting overly broad permissions (avoid `Owner` or `*` wildcards).
3. If a temporary firewall IP exception was added for testing, remove it after verification.

## Prevention
- Prefer **Managed Identities + RBAC data-plane roles** over account keys or long-lived SAS tokens.
- Document required roles per application in a short RBAC matrix.
- Enable **Azure Storage Diagnostic Logs** (`StorageRead`, `StorageWrite`, `StorageDelete`) to Log Analytics for fast 403 root-cause lookup.
