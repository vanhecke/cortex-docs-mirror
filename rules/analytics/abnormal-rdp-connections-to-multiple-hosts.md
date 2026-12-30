# Abnormal RDP connections to multiple hosts

ID: analytics/abnormal-rdp-connections-to-multiple-hosts
Severity: Informational
Type: analytics
MITRE: Remote Services: Remote Desktop Protocol (T1021.001)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Tags: NDR Lateral Movement Analytics, Enhanced RDP Analytics

The endpoint attempted to initiate rare RDP connections to multiple hosts.

## Goal

Attackers may attempt to move laterally across the network by using compromised accounts or machines to connect to remote hosts via the RDP protocol.

## Response

Inspect the legitimacy of the user initiating the RDP connections. Verify that this activity is not part of routine IT operations.

## Variation 1: Abnormal RDP connections to multiple hosts

Severity: Low
