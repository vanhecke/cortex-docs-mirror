# Multiple discovery commands on a Linux host by the same process
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Remote System Discovery (T1018); System Information Discovery (T1082); System Network Configuration Discovery (T1016); System Service Discovery (T1007)
ReqData: XDR Agent
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-discovery-commands-on-a-linux-host-by-the-same-process

## Description

The alerted process performed multiple consecutive discovery commands in a short timeframe.

## Attacker's goals

Collect information about the host, network and user configuration for lateral movement and privilege escalation.

## Investigative actions

Verify if the script or process initiating the discovery commands is benign. Verify that this isn't sanctioned IT activity. Look for other hosts executing similar commands.

## Variations (fields that differ from the rule above)

### Multiple discovery commands on a Linux host by the same process
Sev: Medium

### Multiple discovery commands on a Linux host by the same process
Sev: Low
