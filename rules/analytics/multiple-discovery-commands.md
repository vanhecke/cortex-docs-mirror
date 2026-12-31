# Multiple discovery commands
Sev: Low
Tactic: Discovery (TA0007)
Tech: Remote System Discovery (T1018); System Information Discovery (T1082); System Network Configuration Discovery (T1016); System Service Discovery (T1007)
ReqData: XDR Agent
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-discovery-commands

## Description

The alerted causality performed multiple discovery commands in a short timeframe.

## Attacker's goals

Collect information about the host, network and user configuration for lateral movement and privilege escalation.

## Investigative actions

Verify if the script or process initiating the discovery commands is benign. Verify that this isn't sanctioned IT activity. Look for other hosts executing similar commands.

## Variations (fields that differ from the rule above)

### Multiple discovery commands from a web server CGO
Sev: Medium
Tactic: Persistence (TA0003); Discovery (TA0007)
Tech: Server Software Component: Web Shell (T1505.003); Remote System Discovery (T1018); System Information Discovery (T1082); System Network Configuration Discovery (T1016); System Service Discovery (T1007)

### Multiple discovery commands from an SQL server CGO
Sev: Medium
Tactic: Persistence (TA0003); Discovery (TA0007)
Tech: Server Software Component: SQL Stored Procedures (T1505.001); Remote System Discovery (T1018); System Information Discovery (T1082); System Network Configuration Discovery (T1016); System Service Discovery (T1007)

### Multiple discovery commands from an unsigned causality
Sev: Medium

### Multiple discovery commands from a standard IT tool
Sev: Informational
