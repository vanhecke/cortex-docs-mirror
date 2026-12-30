# Multiple discovery commands on a Windows host by the same process

ID: analytics/multiple-discovery-commands-on-a-windows-host-by-the-same-process
Severity: Low
Type: analytics
MITRE: Remote System Discovery (T1018), System Information Discovery (T1082), System Network Configuration Discovery (T1016), System Service Discovery (T1007)
Tactics: Discovery (TA0007)
Data sources: XDR Agent

The alerted process performed multiple discovery commands in a short timeframe.

## Goal

Collect information about the host, network and user configuration for lateral movement and privilege escalation.

## Response

Verify if the script or process initiating the discovery commands is benign. Verify that this isn't sanctioned IT activity. Look for other hosts executing similar commands.

## Variation 1: Remote Multiple discovery commands on a Windows host by the same IP

Name: Remote Multiple discovery commands on a Windows host by the same IP
Severity: High
MITRE: Remote Services (T1021), Remote System Discovery (T1018), System Information Discovery (T1082), System Network Configuration Discovery (T1016), System Service Discovery (T1007)
Tactics: Lateral Movement (TA0008), Discovery (TA0007)

## Variation 2: Multiple discovery commands on a Windows host by the same process from a web server CGO

Name: Multiple discovery commands on a Windows host by the same process from a web server CGO
Severity: Medium
MITRE: Server Software Component: Web Shell (T1505.003), Remote System Discovery (T1018), System Information Discovery (T1082), System Network Configuration Discovery (T1016), System Service Discovery (T1007)
Tactics: Persistence (TA0003), Discovery (TA0007)

## Variation 3: Multiple discovery commands on a Windows host by the same process from an SQL server CGO

Name: Multiple discovery commands on a Windows host by the same process from an SQL server CGO
Severity: Medium
MITRE: Server Software Component: SQL Stored Procedures (T1505.001), Remote System Discovery (T1018), System Information Discovery (T1082), System Network Configuration Discovery (T1016), System Service Discovery (T1007)
Tactics: Persistence (TA0003), Discovery (TA0007)

## Variation 4: Multiple discovery commands on a Windows host by the same process from a remote CGO

Name: Multiple discovery commands on a Windows host by the same process from a remote CGO
Severity: Medium
MITRE: Remote Services (T1021), Remote System Discovery (T1018), System Information Discovery (T1082), System Network Configuration Discovery (T1016), System Service Discovery (T1007)
Tactics: Lateral Movement (TA0008), Discovery (TA0007)

## Variation 5: Rare Multiple discovery commands on a Windows host by the same process

Name: Rare Multiple discovery commands on a Windows host by the same process
Severity: Medium
