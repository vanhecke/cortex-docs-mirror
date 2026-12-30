# Multiple Rare Process Executions in Organization

ID: analytics/multiple-rare-process-executions-in-organization
Severity: Informational
Type: analytics
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Modules: Identity Analytics

Multiple unusual processes were executed in the organization. This may be indicative of a compromised account.

## Goal

Unusual processes may be executed for various purposes, including exfiltration, lateral movement, etc.

## Response

Investigate the processes that were executed to determine if they were used for legitimate purposes or malicious activity.
