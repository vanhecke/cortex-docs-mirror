# Interactive local account enumeration
Sev: Low
Tactic: Discovery (TA0007); Credential Access (TA0006)
Tech: Account Discovery (T1087); Brute Force (T1110)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/interactive-local-account-enumeration

## Description

Multiple non-existing accounts attempted interactive local logins to a host within a short period. This may indicate that an attacker has physical access to the host and is trying to enumerate accounts.

## Attacker's goals

Discover valid accounts to gain credentials.

## Investigative actions

Check if the login attempts were part of a legitimate misunderstanding of the system or part of an attack.
