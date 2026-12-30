# MFA was disabled for an Azure identity

ID: analytics/mfa-was-disabled-for-an-azure-identity
Severity: Low
Type: analytics_bioc
MITRE: Modify Authentication Process: Multi-Factor Authentication (T1556.006)
Tactics: Credential Access (TA0006), Persistence (TA0003), Defense Impairment (TA0112)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

MFA was disabled for the user.

## Goal

This allows the attacker to connect using this account without the need for the additional layer of authentication.

## Response

Follow further actions by the initiator. Check the login activity from this account. Follow further actions done by this account.

## Variation 1: Suspicious MFA was disabled for an Azure identity

Name: Suspicious MFA was disabled for an Azure identity
Severity: Medium

## Variation 2: MFA was disabled for an Azure identity regularly by the user

Name: MFA was disabled for an Azure identity regularly by the user
Severity: Informational
