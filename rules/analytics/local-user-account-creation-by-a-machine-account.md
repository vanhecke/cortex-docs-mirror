# Local user account creation by a machine account
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts: Local Accounts (T1078.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/local-user-account-creation-by-a-machine-account

## Description

A machine account was observed creating a rare local user account.

## Attacker's goals

Persistence using a valid account.

## Investigative actions

Check the machine that created the user account and verify its activity. Check if the machine account is supposed to create user accounts. Investigate whether the same account was created on different hosts as part of an installation process.
