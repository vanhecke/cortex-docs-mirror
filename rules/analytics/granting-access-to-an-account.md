# Granting Access to an Account
Sev: Informational
Tactic: Initial Access (TA0001); Credential Access (TA0006)
Tech: Valid Accounts (T1078); Unsecured Credentials (T1552); Modify Authentication Process (T1556); OS Credential Dumping (T1003); Brute Force (T1110); Forge Web Credentials (T1606)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/granting-access-to-an-account

## Description

Azure access has been granted to an account.

## Attacker's goals

Gain unauthorized access to an account.* Gain access to sensitive data.

## Investigative actions

Check the account access logs to determine the source of the access.* Check the account activity logs to determine the purpose of the access.
