# Sensitive account password reset attempt

ID: analytics/sensitive-account-password-reset-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

An attempt was made to reset a sensitive account's password.

## Goal

An attacker may attempt to gain access to the account.

## Response

Verify this action with the user who performed the change.

## Variation 1: Sensitive account password reset attempt for the first time

Name: Sensitive account password reset attempt for the first time
Severity: Low
