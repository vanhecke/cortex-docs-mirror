# Remote account enumeration
Sev: Informational
Tactic: Discovery (TA0007); Credential Access (TA0006)
Tech: Account Discovery (T1087); Brute Force (T1110)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/remote-account-enumeration

## Description

Multiple non-existing accounts failed to remotely log in to a host in a short period of time. This may indicate an attacker is trying to remotely enumerate accounts.

## Attacker's goals

Discover valid accounts to gain credentials.

## Investigative actions

Check if the login attempts were part of a legitimate misunderstanding of the system or part of an attack.

## Variations (fields that differ from the rule above)

### Suspicious Remote domain account enumeration
Sev: Medium

### Remote account enumeration on domain accounts
Sev: Low
