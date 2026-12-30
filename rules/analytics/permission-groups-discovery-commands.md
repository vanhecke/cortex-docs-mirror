# Permission Groups discovery commands

ID: analytics/permission-groups-discovery-commands
Severity: Informational
Type: analytics_bioc
MITRE: Permission Groups Discovery: Local Groups (T1069.001)
Tactics: Discovery (TA0007)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

Permission group discovery command execution.

## Goal

Collect information about the host.

## Response

Verify if the script or process initiating the discovery commands is benign. Verify that this isn't sanctioned IT activity. Look for other hosts executing similar commands.

## Variation 1: Permission Groups discovery commands in a Kubernetes pod

Name: Permission Groups discovery commands in a Kubernetes pod
