# Incident Report / Support Case Study Template

Use this template to document troubleshooting tickets or lab incidents cleanly.  
**Reminder:** Replace all subscription IDs, IPs, hostnames, emails, and customer names with placeholders before committing.

## Summary
- **Ticket / Case ID:** `INC-000` (sanitized)
- **Date / Time (UTC):** `YYYY-MM-DD HH:MM`
- **Severity:** `Sev 1 / Sev 2 / Sev 3`
- **Affected Service:** e.g., Azure VM / Storage Account / VNet / Azure Backup
- **Impact:** Who or what was affected, and for how long?

## Symptom
- Exact error message or alert received
- Scope (single user vs. all users, single resource vs. multiple)
- Recent changes (deployments, NSG edits, patching, RBAC updates)

## Triage & Diagnostics Performed
List only the **read-only checks** run and what each returned:
1. Command / check:
   - Result:
2. Command / check:
   - Result:

## Root Cause
Clear 1–3 sentence explanation of the confirmed technical cause (avoid speculation; note hypotheses separately if still investigating).

## Resolution
Exact change applied, who approved it, and rollback plan if applicable.

## Verification
How recovery was confirmed (metric normal, HTTP 200, login succeeded, alert resolved).

## Follow-Up / Prevention
- [ ] Alerting or monitoring improvement
- [ ] Documentation or runbook update
- [ ] Security / least-privilege review
- [ ] Cost / cleanup check (for lab reproductions)
