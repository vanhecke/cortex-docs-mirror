# User discovery via WMI query execution
Sev: Informational
Tactic: Execution (TA0002); Discovery (TA0007)
Tech: Windows Management Instrumentation (T1047); System Owner/User Discovery (T1033); Account Discovery (T1087)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/user-discovery-via-wmi-query-execution

## Description

Attackers or malware may use WMI queries to list the users of a host, and potentially its owner.

## Attacker's goals

Attacker or malware can use WMI queries to discover host users and enumerate a huge amount of information.

## Investigative actions

Examine the process that executed the WMI query and verify that the process is from a trusted source. Inspect the system for suspicious activity that is related to that process.

## Variations (fields that differ from the rule above)

### User discovery via WMI query execution by an unsigned process
Sev: Low

### User modification via WMIC query execution
Sev: Low
Tactic: Execution (TA0002); Persistence (TA0003)
Tech: Windows Management Instrumentation (T1047); Account Manipulation (T1098)

**Description:**
Attackers or malware may use WMI queries to modify the users of a host, and potentially its owner.

### User discovery via WMIC query execution
