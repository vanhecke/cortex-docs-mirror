# The Linux system firewall was disabled
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify System Firewall (T1686)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 10 Minutes
src: analytics-alerts/alerts-by-name/the-linux-system-firewall-was-disabled

## Description

The system firewall was disabled.

## Attacker's goals

Exfiltrate data or move laterally in the organization.

## Investigative actions

Examine the command to understand which ip or port were affected. Check the communication allowed by the created firewall rule.
