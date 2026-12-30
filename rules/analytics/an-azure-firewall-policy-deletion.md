# An Azure Firewall policy deletion

ID: analytics/an-azure-firewall-policy-deletion
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud

An Azure Firewall policy was deleted. An attacker might use this technique to disable network defenses.

## Goal

Exfiltrate information, network persistence of a service/resource.

## Response

Check which subnets or specific IP addresses were affected by the change. Check which services were accessed after the firewall change and via which protocols or network traffic.
