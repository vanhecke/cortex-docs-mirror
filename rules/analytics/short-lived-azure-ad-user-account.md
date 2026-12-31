# Short-lived Azure AD user account
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Valid Accounts (T1078)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/short-lived-azure-ad-user-account

## Description

An Azure AD user was created and deleted within a short period of time.

## Attacker's goals

Evasion using a valid account.

## Investigative actions

Check the user who created the account and verify the activity. Confirm that the account creation was not accidental.

## Variations (fields that differ from the rule above)

### Abnormal Short-lived Azure AD user account
Sev: Low
