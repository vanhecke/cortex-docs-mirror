# Linux system firewall was modified
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify System Firewall (T1686)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/linux-system-firewall-was-modified

## Description

The system firewall was modified.

## Attacker's goals

Exfiltrate data or move laterally in the organization.

## Investigative actions

Examine the command to understand which IPs or ports were affected. Check the communication allowed by the modified firewall rule.
