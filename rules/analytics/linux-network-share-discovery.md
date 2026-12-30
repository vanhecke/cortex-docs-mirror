# Linux network share discovery

ID: analytics/linux-network-share-discovery
Severity: Informational
Type: analytics_bioc
MITRE: Network Share Discovery (T1135)
Tactics: Discovery (TA0007)
Data sources: XDR Agent

An adversary might use known tools to discover SMB shares within the compromised network.

## Goal

Exfiltrate or hide sensitive data.

## Response

Check if the action was done using an automation service. Check if there are any other suspicious activities originated from the same machine/executing user.
