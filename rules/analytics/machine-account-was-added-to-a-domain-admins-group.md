# Machine account was added to a domain admins group
Sev: Medium
Tactic: Privilege Escalation (TA0004)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/machine-account-was-added-to-a-domain-admins-group

## Description

A machine account was added to a domain admins group.

## Attacker's goals

Privilege escalation using a valid account.

## Investigative actions

Check the user who added the account to the group and verify its activity.
