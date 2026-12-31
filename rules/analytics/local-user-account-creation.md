# Local user account creation
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts: Local Accounts (T1078.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/local-user-account-creation

## Description

A user was observed creating a rare local user account.

## Attacker's goals

Persistence using a valid account.

## Investigative actions

Check the user who created the account and verify its activity. Investigate whether the same account was created on different hosts as part of an installation process.

## Variations (fields that differ from the rule above)

### Suspicious local user account creation
Sev: Low

**Description:**
A user was observed creating a rare local user account. This user has not been seen creating user accounts in the past 30 days.
