# RDP Connection to localhost

ID: analytics/rdp-connection-to-localhost
Severity: Medium
Type: analytics_bioc
MITRE: Remote Services: Remote Desktop Protocol (T1021.001)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Tags: Enhanced RDP Analytics

An RDP connection to localhost can be used for privilege escalation by leveraging Windows accessibility features.

## Goal

An attacker may initiate RDP tunneling for a more convenient and stable interface.

## Response

Identify the process/user performing RDP and check that it is authorized. Check whether the initiating process also connects to an external host.
