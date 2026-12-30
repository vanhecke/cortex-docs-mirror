# NTLM Brute Force on a Service Account

ID: analytics/ntlm-brute-force-on-a-service-account
Severity: Low
Type: analytics
MITRE: Brute Force (T1110)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Modules: Identity Analytics
Tags: Non-Human Identity Analytics

A service account attempted to authenticate to a target using NTLM an excessive number of times in a short period. This may indicate a NTLM brute-force attack.

## Goal

The attacker attempts to gain access to the service accounts.

## Response

Verify any successful authentication by the user account referenced by the alert, as these can indicate the attacker managed to guess the credentials.
