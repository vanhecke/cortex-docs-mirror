# Azure AD PIM elevation request

ID: analytics/azure-ad-pim-elevation-request
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Privilege Escalation (TA0004)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An Azure AD PIM elevation request was denied/approved.

## Goal

Getting elevated permissions to perform malicious actions.

## Response

Check if the elevation is authorized. Follow further actions or suspicious logins from the elevated account.
