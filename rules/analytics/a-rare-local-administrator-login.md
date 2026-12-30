# A rare local administrator login

ID: analytics/a-rare-local-administrator-login
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001)
Data sources: XDR Agent
Modules: Identity Analytics

A rare local administrator login was observed. This may indicate an attempt to change sensitive settings on the host.

## Goal

The attacker attempts to change sensitive settings on the host.

## Response

Check for any other suspicious activity related to the host and the user involved in the alert.

## Variation 1: Suspicious local administrator login

Name: Suspicious local administrator login
Severity: Low
