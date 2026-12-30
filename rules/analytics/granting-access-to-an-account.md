# Granting Access to an Account

ID: analytics/granting-access-to-an-account
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078), Unsecured Credentials (T1552), Modify Authentication Process (T1556), OS Credential Dumping (T1003), Brute Force (T1110), Forge Web Credentials (T1606)
Tactics: Initial Access (TA0001), Credential Access (TA0006)
Data sources: Azure Audit Log
Modules: Cloud

Azure access has been granted to an account.

## Goal

Gain unauthorized access to an account.* Gain access to sensitive data.

## Response

Check the account access logs to determine the source of the access.* Check the account activity logs to determine the purpose of the access.
