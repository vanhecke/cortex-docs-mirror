# Suspicious Azure AD interactive sign-in using PowerShell

ID: analytics/suspicious-azure-ad-interactive-sign-in-using-powershell
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001)
Data sources: AzureAD
Modules: Identity Analytics

A user interactively logged in to Azure AD via PowerShell.

## Goal

The attacker attempts to gain access to the organization's resources.

## Response

Analyze the actions taken by the user during the session and verify that this is a legitimate session. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity).

## Variation 1: Unusual Azure AD interactive sign-in using PowerShell

Name: Unusual Azure AD interactive sign-in using PowerShell
Severity: Low
Description: A user interactively logged in to Azure AD via PowerShell from an unusual geolocation or ASN.
