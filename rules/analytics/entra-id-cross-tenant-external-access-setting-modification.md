# Entra ID cross-tenant external access setting modification

ID: analytics/entra-id-cross-tenant-external-access-setting-modification
Severity: Informational
Type: analytics_bioc
MITRE: Domain or Tenant Policy Modification (T1484)
Tactics: Privilege Escalation (TA0004)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module

A user modified Entra ID cross-tenant external access / B2B collaboration settings. Adding or loosening a partner tenant can establish persistent external access from an attacker-controlled tenant.

## Goal

An attacker may modify cross-tenant access settings to grant a controlled external tenant persistent B2B collaboration access into the organization, aiding persistence and lateral movement.

## Response

Verify whether the acting account is authorized to change cross-tenant access settings. Review which partner tenant was added, updated, or removed and whether it is trusted. Examine other activity performed by the account and the originating IP address.
