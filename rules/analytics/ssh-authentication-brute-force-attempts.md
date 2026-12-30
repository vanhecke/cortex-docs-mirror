# SSH authentication brute force attempts

ID: analytics/ssh-authentication-brute-force-attempts
Severity: Informational
Type: analytics
MITRE: Brute Force (T1110)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Modules: Identity Analytics

A user attempted to authenticate via SSH an excessive number of times in a short period. This may indicate a brute force attack.

## Goal

Attackers attempt to log in to a remote host.

## Response

Verify any successful authentication by the user account referenced by the alert, as these can indicate the attacker managed to guess the credentials.

## Variation 1: Successful SSH Brute Force

Name: Successful SSH Brute Force
Severity: Low
Description: A user successfully authenticated via SSH after an excessive number of failures in a short period.

## Variation 2: Possible SSH Brute Force

Name: Possible SSH Brute Force
Severity: Low
