# A rare local administrator login
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-rare-local-administrator-login

## Description

A rare local administrator login was observed. This may indicate an attempt to change sensitive settings on the host.

## Attacker's goals

The attacker attempts to change sensitive settings on the host.

## Investigative actions

Check for any other suspicious activity related to the host and the user involved in the alert.

## Variations (fields that differ from the rule above)

### Suspicious local administrator login
Sev: Low
