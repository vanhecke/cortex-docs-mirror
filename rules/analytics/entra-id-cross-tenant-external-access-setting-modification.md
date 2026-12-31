# Entra ID cross-tenant external access setting modification
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Domain or Tenant Policy Modification (T1484)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/entra-id-cross-tenant-external-access-setting-modification

## Description

A user modified Entra ID cross-tenant external access / B2B collaboration settings. Adding or loosening a partner tenant can establish persistent external access from an attacker-controlled tenant.

## Attacker's goals

An attacker may modify cross-tenant access settings to grant a controlled external tenant persistent B2B collaboration access into the organization, aiding persistence and lateral movement.

## Investigative actions

Verify whether the acting account is authorized to change cross-tenant access settings. Review which partner tenant was added, updated, or removed and whether it is trusted. Examine other activity performed by the account and the originating IP address.
