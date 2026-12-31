# Azure AD PIM role settings change
Sev: Low
Tactic: Stealth (TA0005); Privilege Escalation (TA0004)
Tech: Abuse Elevation Control Mechanism (T1548); Valid Accounts (T1078)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/azure-ad-pim-role-settings-change

## Description

An identity changed the PIM role settings.

## Attacker's goals

An attacker can modify the PIM role settings to make it easier to acquire a privileged account.

## Investigative actions

Check what role settings have been updated. Check whether the user changing the settings is permitted to perform such actions.

## Variations (fields that differ from the rule above)

### Suspicious Azure AD PIM role settings change
Sev: Medium

**Description:**
An identity modified the PIM role settings to a less secure configuration for a privileged role.
