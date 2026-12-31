# A user modified an Okta MFA factor
Sev: Informational
Tactic: Credential Access (TA0006); Persistence (TA0003)
Tech: Modify Authentication Process (T1556); Modify Authentication Process: Multi-Factor Authentication (T1556.006)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-modified-an-okta-mfa-factor

## Description

An Okta MFA factor was modified by a user, suggesting a potential compromise of the account.

## Attacker's goals

An attacker is attempting to gain access to an account secured with MFA.

## Investigative actions

Contact the user and ensure the operation was legitimate. Check if the user modifies more factors. If the user activates a weak factor, check for abnormal successful sign-ins from different countries and times. If the user deactivates a strong factor, check if he authenticates with unusual factors and checks for abnormal successful sign-ins from different countries and times.

## Variations (fields that differ from the rule above)

### Abnormal Okta MFA Factor Authentication Modification
Sev: Low

**Description:**
An OKTA MFA factor was modified by a user with suspicious conditions.
