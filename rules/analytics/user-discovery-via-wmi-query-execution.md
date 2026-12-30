# User discovery via WMI query execution

ID: analytics/user-discovery-via-wmi-query-execution
Severity: Informational
Type: analytics_bioc
MITRE: Windows Management Instrumentation (T1047), System Owner/User Discovery (T1033), Account Discovery (T1087)
Tactics: Execution (TA0002), Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Attackers or malware may use WMI queries to list the users of a host, and potentially its owner.

## Goal

Attacker or malware can use WMI queries to discover host users and enumerate a huge amount of information.

## Response

Examine the process that executed the WMI query and verify that the process is from a trusted source. Inspect the system for suspicious activity that is related to that process.

## Variation 1: User discovery via WMI query execution by an unsigned process

Name: User discovery via WMI query execution by an unsigned process
Severity: Low

## Variation 2: User modification via WMIC query execution

Name: User modification via WMIC query execution
Severity: Low
Description: Attackers or malware may use WMI queries to modify the users of a host, and potentially its owner.
MITRE: Windows Management Instrumentation (T1047), Account Manipulation (T1098)
Tactics: Execution (TA0002), Persistence (TA0003)

## Variation 3: User discovery via WMIC query execution

Name: User discovery via WMIC query execution
