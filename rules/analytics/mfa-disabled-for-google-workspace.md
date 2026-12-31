# MFA Disabled for Google Workspace
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Modify Authentication Process (T1556); Modify Authentication Process: Multi-Factor Authentication (T1556.006)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/mfa-disabled-for-google-workspace

## Description

An administrator has disabled Multi-Factor Authentication for Google Workspace users.

## Attacker's goals

Gain access to Google Workspace accounts with disabled MFA. Exploit Google Workspace accounts with weaker security. Steal sensitive data from Google Workspace accounts.

## Investigative actions

Check the MFA settings for the Google Workspace users. Identify the users who have MFA disabled and investigate the reason for it. Check the security log to see if there have been any suspicious activities in the account.

## Variations (fields that differ from the rule above)

### MFA Disabled for Google Workspace from an unusual caller IP ASN
