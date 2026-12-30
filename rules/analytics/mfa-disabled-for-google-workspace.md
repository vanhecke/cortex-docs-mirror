# MFA Disabled for Google Workspace

ID: analytics/mfa-disabled-for-google-workspace
Severity: Low
Type: analytics_bioc
MITRE: Modify Authentication Process (T1556), Modify Authentication Process: Multi-Factor Authentication (T1556.006)
Tactics: Credential Access (TA0006)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

An administrator has disabled Multi-Factor Authentication for Google Workspace users.

## Goal

Gain access to Google Workspace accounts with disabled MFA. Exploit Google Workspace accounts with weaker security. Steal sensitive data from Google Workspace accounts.

## Response

Check the MFA settings for the Google Workspace users. Identify the users who have MFA disabled and investigate the reason for it. Check the security log to see if there have been any suspicious activities in the account.

## Variation 1: MFA Disabled for Google Workspace from an unusual caller IP ASN

Name: MFA Disabled for Google Workspace from an unusual caller IP ASN
