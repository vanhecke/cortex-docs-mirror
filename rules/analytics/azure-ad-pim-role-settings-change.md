# Azure AD PIM role settings change

ID: analytics/azure-ad-pim-role-settings-change
Severity: Low
Type: analytics_bioc
MITRE: Abuse Elevation Control Mechanism (T1548), Valid Accounts (T1078)
Tactics: Stealth (TA0005), Privilege Escalation (TA0004)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An identity changed the PIM role settings.

## Goal

An attacker can modify the PIM role settings to make it easier to acquire a privileged account.

## Response

Check what role settings have been updated. Check whether the user changing the settings is permitted to perform such actions.

## Variation 1: Suspicious Azure AD PIM role settings change

Name: Suspicious Azure AD PIM role settings change
Severity: Medium
Description: An identity modified the PIM role settings to a less secure configuration for a privileged role.
