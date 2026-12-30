# The Linux system firewall was disabled

ID: analytics/the-linux-system-firewall-was-disabled
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify System Firewall (T1686)
Tactics: Defense Impairment (TA0112)
Data sources: XDR Agent

The system firewall was disabled.

## Goal

Exfiltrate data or move laterally in the organization.

## Response

Examine the command to understand which ip or port were affected. Check the communication allowed by the created firewall rule.
