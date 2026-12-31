# A computer account was promoted to DC
Sev: Low
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation (T1098); Valid Accounts (T1078)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-computer-account-was-promoted-to-dc

## Description

A computer account was promoted to a domain controller via a User Account Control (UAC) change.

## Attacker's goals

An attacker may attempt to gain domain administrator privileges.

## Investigative actions

Verify if the domain controller promotion is expected. Check if the computer account is a new account. Confirm this action with the user who performed the change. Follow actions by the account and if it performed a DCSync.
