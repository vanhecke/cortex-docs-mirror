# Linux system firewall was modified

ID: analytics/linux-system-firewall-was-modified
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify System Firewall (T1686)
Tactics: Defense Impairment (TA0112)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

The system firewall was modified.

## Goal

Exfiltrate data or move laterally in the organization.

## Response

Examine the command to understand which IPs or ports were affected. Check the communication allowed by the modified firewall rule.
