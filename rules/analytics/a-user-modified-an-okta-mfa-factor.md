# A user modified an Okta MFA factor

ID: analytics/a-user-modified-an-okta-mfa-factor
Severity: Informational
Type: analytics_bioc
MITRE: Modify Authentication Process (T1556), Modify Authentication Process: Multi-Factor Authentication (T1556.006)
Tactics: Credential Access (TA0006), Persistence (TA0003)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

An Okta MFA factor was modified by a user, suggesting a potential compromise of the account.

## Goal

An attacker is attempting to gain access to an account secured with MFA.

## Response

Contact the user and ensure the operation was legitimate. Check if the user modifies more factors. If the user activates a weak factor, check for abnormal successful sign-ins from different countries and times. If the user deactivates a strong factor, check if he authenticates with unusual factors and checks for abnormal successful sign-ins from different countries and times.

## Variation 1: Abnormal Okta MFA Factor Authentication Modification

Name: Abnormal Okta MFA Factor Authentication Modification
Severity: Low
Description: An OKTA MFA factor was modified by a user with suspicious conditions.
