# Multiple Rare LOLBIN Process Executions by User

ID: analytics/multiple-rare-lolbin-process-executions-by-user
Severity: Low
Type: analytics
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Modules: Identity Analytics

A user executed multiple living-off-the-land binary (LOLBIN) processes that are unusual for this user. This may be indicative of a compromised account.

## Goal

Unusual processes may be executed for various purposes, including exfiltration, lateral movement, etc.

## Response

Investigate the processes that were executed to determine if they were used for legitimate purposes or malicious activity.

## Variation 1: Multiple curl process executions by user

Name: Multiple curl process executions by user
Severity: Informational
