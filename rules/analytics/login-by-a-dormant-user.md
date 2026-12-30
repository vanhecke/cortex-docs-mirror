# Login by a dormant user

ID: analytics/login-by-a-dormant-user
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Modules: Identity Analytics

A dormant user logged on after having been unused for a month or longer. This may indicate the account is misused by an attacker.

## Goal

Use a compromised user account that has not been used for a long time and is therefore less likely to be noticed.

## Response

Confirm that the activity is benign (e.g. the user returned from a long leave of absence). See whether there are other abnormal actions done by the user (e.g. files\commands\other logins). Check whether you have issues with your Cloud Identity Engine failing to sync data from Active Directory.

## Variation 1: Cached interactive login by a dormant user

Name: Cached interactive login by a dormant user
