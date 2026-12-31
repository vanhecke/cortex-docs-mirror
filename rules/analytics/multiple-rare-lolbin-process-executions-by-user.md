# Multiple Rare LOLBIN Process Executions by User
Sev: Low
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 30 Days
src: analytics-alerts/alerts-by-name/multiple-rare-lolbin-process-executions-by-user

## Description

A user executed multiple living-off-the-land binary (LOLBIN) processes that are unusual for this user. This may be indicative of a compromised account.

## Attacker's goals

Unusual processes may be executed for various purposes, including exfiltration, lateral movement, etc.

## Investigative actions

Investigate the processes that were executed to determine if they were used for legitimate purposes or malicious activity.

## Variations (fields that differ from the rule above)

### Multiple curl process executions by user
Sev: Informational
