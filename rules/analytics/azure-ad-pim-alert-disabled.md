# Azure AD PIM alert disabled

ID: analytics/azure-ad-pim-alert-disabled
Severity: Medium
Type: analytics_bioc
MITRE: Domain or Tenant Policy Modification (T1484)
Tactics: Defense Impairment (TA0112)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An identity disabled an Azure AD PIM alert.

## Goal

An attacker might want to disable alerts associated with authentication requirements for privileged access. This may allow malicious activities to go unnoticed.

## Response

Check what alert was disabled. Check whether the user that disabled the alert is permitted to perform such actions.
