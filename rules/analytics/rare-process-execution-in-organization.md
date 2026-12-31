# Rare process execution in organization
Sev: Informational
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 30 Days
src: analytics-alerts/alerts-by-name/rare-process-execution-in-organization

## Description

An unusual process was executed in the organization. This may be indicative of a compromised account.

## Attacker's goals

Unusual processes may be executed for various purposes, including exfiltration, lateral movement, etc.

## Investigative actions

Investigate the process that was executed to determine if it was used for legitimate purposes or malicious activity.
