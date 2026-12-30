# Multiple discovery commands on a Linux host by the same process

ID: analytics/multiple-discovery-commands-on-a-linux-host-by-the-same-process
Severity: Informational
Type: analytics
MITRE: Remote System Discovery (T1018), System Information Discovery (T1082), System Network Configuration Discovery (T1016), System Service Discovery (T1007)
Tactics: Discovery (TA0007)
Data sources: XDR Agent

The alerted process performed multiple consecutive discovery commands in a short timeframe.

## Goal

Collect information about the host, network and user configuration for lateral movement and privilege escalation.

## Response

Verify if the script or process initiating the discovery commands is benign. Verify that this isn't sanctioned IT activity. Look for other hosts executing similar commands.

## Variation 1: Multiple discovery commands on a Linux host by the same process

Severity: Medium

## Variation 2: Multiple discovery commands on a Linux host by the same process

Severity: Low
