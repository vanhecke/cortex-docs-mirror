# Multiple discovery-like commands

ID: analytics/multiple-discovery-like-commands
Severity: Informational
Type: analytics
MITRE: Remote System Discovery (T1018), System Information Discovery (T1082), System Network Configuration Discovery (T1016), System Service Discovery (T1007)
Tactics: Discovery (TA0007)
Data sources: XDR Agent

The alerted process performed multiple consecutive discovery commands in a short time frame.

## Goal

Collect information about the host, network and user configuration for lateral movement and privilege escalation.

## Response

Verify if the script or process initiating the discovery commands is benign. Verify that this isn't sanctioned IT activity. Look for other hosts executing similar commands.

## Variation 1: Multiple discovery-like commands by web server process

Name: Multiple discovery-like commands by web server process
Severity: Low
Description: The web server process performed multiple consecutive discovery commands in a short time frame.

## Variation 2: Multiple discovery-like commands on a Linux host

Name: Multiple discovery-like commands on a Linux host

## Variation 3: Multiple discovery-like commands
