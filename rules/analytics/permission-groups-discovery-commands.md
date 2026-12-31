# Permission Groups discovery commands
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Permission Groups Discovery: Local Groups (T1069.001)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/permission-groups-discovery-commands

## Description

Permission group discovery command execution.

## Attacker's goals

Collect information about the host.

## Investigative actions

Verify if the script or process initiating the discovery commands is benign. Verify that this isn't sanctioned IT activity. Look for other hosts executing similar commands.

## Variations (fields that differ from the rule above)

### Permission Groups discovery commands in a Kubernetes pod
