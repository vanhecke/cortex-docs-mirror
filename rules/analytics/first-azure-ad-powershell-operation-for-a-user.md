# First Azure AD PowerShell operation for a user

ID: analytics/first-azure-ad-powershell-operation-for-a-user
Severity: Low
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A user performed an Azure AD operation using a PowerShell user-agent for the first time.

## Goal

Achieve initial access to a company's resources.

## Response

Follow the actions the user performed using PowerShell. Confirm with the user that the action was intended.
