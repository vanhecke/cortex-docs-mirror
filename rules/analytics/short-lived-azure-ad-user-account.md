# Short-lived Azure AD user account

ID: analytics/short-lived-azure-ad-user-account
Severity: Informational
Type: analytics
MITRE: Valid Accounts (T1078)
Tactics: Stealth (TA0005)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An Azure AD user was created and deleted within a short period of time.

## Goal

Evasion using a valid account.

## Response

Check the user who created the account and verify the activity. Confirm that the account creation was not accidental.

## Variation 1: Abnormal Short-lived Azure AD user account

Name: Abnormal Short-lived Azure AD user account
Severity: Low
