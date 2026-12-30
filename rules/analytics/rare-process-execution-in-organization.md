# Rare process execution in organization

ID: analytics/rare-process-execution-in-organization
Severity: Informational
Type: analytics_bioc
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Modules: Identity Analytics

An unusual process was executed in the organization. This may be indicative of a compromised account.

## Goal

Unusual processes may be executed for various purposes, including exfiltration, lateral movement, etc.

## Response

Investigate the process that was executed to determine if it was used for legitimate purposes or malicious activity.
