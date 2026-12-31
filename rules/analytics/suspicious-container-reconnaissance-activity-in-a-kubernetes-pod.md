# Suspicious container reconnaissance activity in a Kubernetes pod
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Remote System Discovery (T1018); System Information Discovery (T1082); System Network Configuration Discovery (T1016); System Service Discovery (T1007); Container and Resource Discovery (T1613)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-container-reconnaissance-activity-in-a-kubernetes-pod

## Description

A process performed multiple consecutive container discovery commands from within a Kubernetes Pod.

## Attacker's goals

Collect information about the host, network and user configuration for lateral movement and privilege escalation.

## Investigative actions

Verify if the script or process initiating the discovery commands is benign. Verify that this isn't sanctioned IT activity. Look for other hosts executing similar commands.

## Variations (fields that differ from the rule above)

### Suspicious container reconnaissance activity in a Kubernetes pod
Sev: Medium

### Suspicious container reconnaissance activity in a Kubernetes pod
Sev: Low
