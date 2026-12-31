# Suspicious MFA request reported by user in Entra ID
Sev: Informational
Tactic: Persistence (TA0003); Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-mfa-request-reported-by-user-in-entra-id

## Description

A user has flagged an MFA request as suspicious in Microsoft Entra ID. This could indicate a potential compromised user account or unauthorized access attempt.

## Attacker's goals

An attacker may attempt to gain unauthorized access to the account.

## Investigative actions

Check if the authentication attempt was legitimate. Investigate any recent unusual login behavior or IP addresses associated with the account. Verify whether the user has recently changed their authentication methods or account settings. Follow the account for possible suspicious or unusual logins.

## Variations (fields that differ from the rule above)

### Suspicious MFA request reported by a sensitive user in Entra ID
Sev: Low
