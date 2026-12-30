# RDP from an unmanaged endpoint in a typically managed subnet

ID: analytics/rdp-from-an-unmanaged-endpoint-in-a-typically-managed-subnet
Severity: Low
Type: analytics_bioc
MITRE: Remote Services: Remote Desktop Protocol (T1021.001)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent
Tags: Enhanced RDP Analytics

An RDP connection was established from an unmanaged endpoint in a typically managed subnet, indicating a possible lateral movement.

## Goal

Lateral movement to critical assets from an unmanaged host.

## Response

Verify if the source endpoint is authorized to perform RDP connections. Validate that the source endpoint is managed or unmanaged. Investigate the user account used for the RDP connection.

## Variation 1: RDP from an unmanaged endpoint in a typically managed subnet with a significantly higher number of managed endpoints in the subnet

Name: RDP from an unmanaged endpoint in a typically managed subnet with a significantly higher number of managed endpoints in the subnet
Description: An RDP connection was established from an unmanaged endpoint in a typically managed subnet, indicating a possible lateral movement. The source subnet has a significantly higher number of managed endpoints compared to the unmanaged ones.
