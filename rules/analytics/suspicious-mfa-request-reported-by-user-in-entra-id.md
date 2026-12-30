# Suspicious MFA request reported by user in Entra ID

ID: analytics/suspicious-mfa-request-reported-by-user-in-entra-id
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Persistence (TA0003), Initial Access (TA0001)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A user has flagged an MFA request as suspicious in Microsoft Entra ID. This could indicate a potential compromised user account or unauthorized access attempt.

## Goal

An attacker may attempt to gain unauthorized access to the account.

## Response

Check if the authentication attempt was legitimate. Investigate any recent unusual login behavior or IP addresses associated with the account. Verify whether the user has recently changed their authentication methods or account settings. Follow the account for possible suspicious or unusual logins.

## Variation 1: Suspicious MFA request reported by a sensitive user in Entra ID

Name: Suspicious MFA request reported by a sensitive user in Entra ID
Severity: Low
