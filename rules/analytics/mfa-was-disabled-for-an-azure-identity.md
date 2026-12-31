# MFA was disabled for an Azure identity
Sev: Low
Tactic: Credential Access (TA0006); Persistence (TA0003); Defense Impairment (TA0112)
Tech: Modify Authentication Process: Multi-Factor Authentication (T1556.006)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/mfa-was-disabled-for-an-azure-identity

## Description

MFA was disabled for the user.

## Attacker's goals

This allows the attacker to connect using this account without the need for the additional layer of authentication.

## Investigative actions

Follow further actions by the initiator. Check the login activity from this account. Follow further actions done by this account.

## Variations (fields that differ from the rule above)

### Suspicious MFA was disabled for an Azure identity
Sev: Medium

### MFA was disabled for an Azure identity regularly by the user
Sev: Informational
