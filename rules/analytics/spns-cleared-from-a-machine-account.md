# SPNs cleared from a machine account
Sev: Low
Tactic: Privilege Escalation (TA0004); Persistence (TA0003)
Tech: Account Manipulation (T1098); Valid Accounts (T1078)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/spns-cleared-from-a-machine-account

## Description

Service principal names were cleared from a machine account.

## Attacker's goals

Elevate privileges from standard domain user to domain admin.

## Investigative actions

Follow actions performed by the user. Look for associated sAMAccountName rename events.

## Variations (fields that differ from the rule above)

### SPNs cleared from a machine account for the first time
Sev: Medium
