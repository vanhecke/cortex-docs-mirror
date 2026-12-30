# Rare LOLBIN Process Execution by User

ID: analytics/rare-lolbin-process-execution-by-user
Severity: Informational
Type: analytics_bioc
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Modules: Identity Analytics

A user executed a living-off-the-land binary (LOLBIN) process that is unusual for this user. This may be indicative of a compromised account.

## Goal

Unusual processes may be executed for various purposes, including exfiltration, lateral movement, etc.

## Response

Investigate the process that was executed to determine if it was used for legitimate purposes or malicious activity.
