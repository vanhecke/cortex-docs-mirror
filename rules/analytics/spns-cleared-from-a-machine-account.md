# SPNs cleared from a machine account

ID: analytics/spns-cleared-from-a-machine-account
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Valid Accounts (T1078)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Non-Human Identity Analytics

Service principal names were cleared from a machine account.

## Goal

Elevate privileges from standard domain user to domain admin.

## Response

Follow actions performed by the user. Look for associated sAMAccountName rename events.

## Variation 1: SPNs cleared from a machine account for the first time

Name: SPNs cleared from a machine account for the first time
Severity: Medium
