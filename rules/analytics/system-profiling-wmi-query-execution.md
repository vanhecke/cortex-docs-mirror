# System profiling WMI query execution

ID: analytics/system-profiling-wmi-query-execution
Severity: Informational
Type: analytics_bioc
MITRE: Windows Management Instrumentation (T1047), System Information Discovery (T1082)
Tactics: Execution (TA0002), Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Attackers or malware may use WMI queries to identify the system and evade execution in sandbox environments.

## Goal

Attacker or malware can use WMI queries to identify system components and prevent execution in sandbox \ virtualized environments to evade detection.

## Response

Examine the process that executed the WMI query and verify that the process is from a trusted source. Inspect the system for suspicious activity that is related to that process.
