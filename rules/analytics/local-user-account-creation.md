# Local user account creation

ID: analytics/local-user-account-creation
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Local Accounts (T1078.003)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user was observed creating a rare local user account.

## Goal

Persistence using a valid account.

## Response

Check the user who created the account and verify its activity. Investigate whether the same account was created on different hosts as part of an installation process.

## Variation 1: Suspicious local user account creation

Name: Suspicious local user account creation
Severity: Low
Description: A user was observed creating a rare local user account. This user has not been seen creating user accounts in the past 30 days.
