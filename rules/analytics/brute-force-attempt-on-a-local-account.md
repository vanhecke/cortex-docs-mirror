# Brute-force attempt on a local account

ID: analytics/brute-force-attempt-on-a-local-account
Severity: Informational
Type: analytics
MITRE: Brute Force (T1110)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Modules: Identity Analytics

A local user account failed to log in multiple times in a short time period. This may indicate a brute-force attack.

## Goal

The attacker attempts to gain access to the account.

## Response

Verify any successful authentication by the user account referenced by the alert, as these can indicate the attacker managed to guess the credentials.

## Variation 1: Brute force on a local account

Name: Brute force on a local account
Severity: Low
