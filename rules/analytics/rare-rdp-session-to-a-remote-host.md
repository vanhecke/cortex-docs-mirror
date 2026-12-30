# Rare RDP session to a remote host

ID: analytics/rare-rdp-session-to-a-remote-host
Severity: Low
Type: analytics_bioc
MITRE: Remote Services: Remote Desktop Protocol (T1021.001)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent, Third-Party Firewalls
Tags: NDR Lateral Movement Analytics, Enhanced RDP Analytics

The endpoint performed a rare RDP session to a remote host.

## Goal

Attackers may attempt to move laterally over the network by using compromised accounts or machines to connect to remote hosts using the RDP protocol.

## Response

Inspect the legitimacy of the user who initiated the RDP session. Verify that this isn't routine IT activity.

## Variation 1: Rare RDP session to a remote host

Severity: Informational
