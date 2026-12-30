# NTLM Brute Force on an Administrator Account

ID: analytics/ntlm-brute-force-on-an-administrator-account
Severity: Low
Type: analytics
MITRE: Brute Force (T1110)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Modules: Identity Analytics

An administrator account attempted to authenticate using NTLM to a target an excessive number of times in a short period. This may indicate an NTLM brute-force attack.

## Goal

The attacker attempts to gain access to the administrator accounts.

## Response

Verify any successful authentication by the user account referenced by the alert, as these can indicate the attacker managed to guess the credentials.
