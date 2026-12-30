# A computer account was promoted to DC

ID: analytics/a-computer-account-was-promoted-to-dc
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Valid Accounts (T1078)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A computer account was promoted to a domain controller via a User Account Control (UAC) change.

## Goal

An attacker may attempt to gain domain administrator privileges.

## Response

Verify if the domain controller promotion is expected. Check if the computer account is a new account. Confirm this action with the user who performed the change. Follow actions by the account and if it performed a DCSync.
