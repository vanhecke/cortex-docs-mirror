# Account probing

ID: analytics/account-probing
Severity: Low
Type: analytics
MITRE: Valid Accounts (T1078), Brute Force (T1110)
Tactics: Initial Access (TA0001), Credential Access (TA0006)
Data sources: XDR Agent
Modules: Identity Analytics

A user failed to log in to multiple hosts it never accessed before in a short amount of time. This may indicate the account is compromised and an attacker is probing for a host it can access with those credentials.

## Goal

Gain access to hosts by using stolen user-account credentials.

## Response

Check if the user account was compromised, and which resources it could access.
