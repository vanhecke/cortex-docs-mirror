# A user attempted to bypass Okta MFA

ID: analytics/a-user-attempted-to-bypass-okta-mfa
Severity: Low
Type: analytics_bioc
MITRE: Modify Authentication Process (T1556), Multi-Factor Authentication Request Generation (T1621)
Tactics: Credential Access (TA0006)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

A user may have attempted to bypass Okta MFA.

## Goal

An attacker is attempting to gain access to an account secured with MFA.

## Response

Contact the user who attempted to bypass MFA and ensure the request was legitimate. Check if the user successfully authenticated after the event.

## Variation 1: A successful bypass of Okta MFA

Name: A successful bypass of Okta MFA
Description: Suspicious MFA bypass attempt in Okta.
