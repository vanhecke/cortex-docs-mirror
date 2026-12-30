# Suspicious container reconnaissance activity in a Kubernetes pod

ID: analytics/suspicious-container-reconnaissance-activity-in-a-kubernetes-pod
Severity: Informational
Type: analytics
MITRE: Remote System Discovery (T1018), System Information Discovery (T1082), System Network Configuration Discovery (T1016), System Service Discovery (T1007), Container and Resource Discovery (T1613)
Tactics: Discovery (TA0007)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

A process performed multiple consecutive container discovery commands from within a Kubernetes Pod.

## Goal

Collect information about the host, network and user configuration for lateral movement and privilege escalation.

## Response

Verify if the script or process initiating the discovery commands is benign. Verify that this isn't sanctioned IT activity. Look for other hosts executing similar commands.

## Variation 1: Suspicious container reconnaissance activity in a Kubernetes pod

Severity: Medium

## Variation 2: Suspicious container reconnaissance activity in a Kubernetes pod

Severity: Low
