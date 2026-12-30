# Linux local user account creation

ID: analytics/linux-local-user-account-creation
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078), Valid Accounts: Local Accounts (T1078.003)
Tactics: Persistence (TA0003)
Data sources: XDR Agent
Modules: Identity Analytics

A user executed a process associated with user account creation.

## Goal

Persistence using a valid account.

## Response

Check the user who created the account and verify its activity. Investigate whether the same account was created on different hosts as part of an installation process.

## Variation 1: Linux local user account creation by non-root user

Name: Linux local user account creation by non-root user
Severity: Low
Description: A non-root user executed a process associated with user account creation. This user does not regularly create accounts.
