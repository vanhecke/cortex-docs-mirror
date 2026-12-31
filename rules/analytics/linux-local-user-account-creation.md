# Linux local user account creation
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078); Valid Accounts: Local Accounts (T1078.003)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/linux-local-user-account-creation

## Description

A user executed a process associated with user account creation.

## Attacker's goals

Persistence using a valid account.

## Investigative actions

Check the user who created the account and verify its activity. Investigate whether the same account was created on different hosts as part of an installation process.

## Variations (fields that differ from the rule above)

### Linux local user account creation by non-root user
Sev: Low

**Description:**
A non-root user executed a process associated with user account creation. This user does not regularly create accounts.
