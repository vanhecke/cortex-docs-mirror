# Linux network share discovery
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Network Share Discovery (T1135)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/linux-network-share-discovery

## Description

An adversary might use known tools to discover SMB shares within the compromised network.

## Attacker's goals

Exfiltrate or hide sensitive data.

## Investigative actions

Check if the action was done using an automation service. Check if there are any other suspicious activities originated from the same machine/executing user.
