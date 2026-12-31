# An Azure Firewall policy deletion
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/an-azure-firewall-policy-deletion

## Description

An Azure Firewall policy was deleted. An attacker might use this technique to disable network defenses.

## Attacker's goals

Exfiltrate information, network persistence of a service/resource.

## Investigative actions

Check which subnets or specific IP addresses were affected by the change. Check which services were accessed after the firewall change and via which protocols or network traffic.
