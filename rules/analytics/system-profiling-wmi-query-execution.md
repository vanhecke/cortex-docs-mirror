# System profiling WMI query execution
Sev: Informational
Tactic: Execution (TA0002); Discovery (TA0007)
Tech: Windows Management Instrumentation (T1047); System Information Discovery (T1082)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/system-profiling-wmi-query-execution

## Description

Attackers or malware may use WMI queries to identify the system and evade execution in sandbox environments.

## Attacker's goals

Attacker or malware can use WMI queries to identify system components and prevent execution in sandbox \ virtualized environments to evade detection.

## Investigative actions

Examine the process that executed the WMI query and verify that the process is from a trusted source. Inspect the system for suspicious activity that is related to that process.
