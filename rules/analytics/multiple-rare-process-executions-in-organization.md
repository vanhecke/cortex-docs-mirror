# Multiple Rare Process Executions in Organization
Sev: Informational
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 30 Days
src: analytics-alerts/alerts-by-name/multiple-rare-process-executions-in-organization

## Description

Multiple unusual processes were executed in the organization. This may be indicative of a compromised account.

## Attacker's goals

Unusual processes may be executed for various purposes, including exfiltration, lateral movement, etc.

## Investigative actions

Investigate the processes that were executed to determine if they were used for legitimate purposes or malicious activity.
