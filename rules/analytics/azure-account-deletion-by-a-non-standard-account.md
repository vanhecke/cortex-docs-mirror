# Azure account deletion by a non-standard account
Sev: Low
Tactic: Impact (TA0040)
Tech: Account Access Removal (T1531)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-account-deletion-by-a-non-standard-account

## Description

An Azure AD account deletion was performed by a user that doesn't typically delete users.

## Attacker's goals

Interrupt availability and access to Azure by deleting access accounts.

## Investigative actions

Follow further actions by the initiator. Check what services, groups and applications are affected by the deleted user being removed. Check if the deleted user had a privileged role.

## Variations (fields that differ from the rule above)

### Azure account deletion by a non-standard account with high administrative activity
Sev: Informational

**Description:**
An Azure AD account deletion was performed by an identity with high administrative activity that doesn't typically delete users.

### A suspicious Azure account deletion by a non-standard account
Sev: Medium

**Description:**
An Azure AD account deletion was performed by a user that doesn't typically delete users in a suspicious manner.
