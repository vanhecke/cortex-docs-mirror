# Local user account creation by a machine account

ID: analytics/local-user-account-creation-by-a-machine-account
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Local Accounts (T1078.003)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Non-Human Identity Analytics

A machine account was observed creating a rare local user account.

## Goal

Persistence using a valid account.

## Response

Check the machine that created the user account and verify its activity. Check if the machine account is supposed to create user accounts. Investigate whether the same account was created on different hosts as part of an installation process.
