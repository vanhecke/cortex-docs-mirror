# GCP Firewall Rule creation

ID: analytics/gcp-firewall-rule-creation
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
Tactics: Defense Impairment (TA0112)
Data sources: Gcp Audit Log
Modules: Cloud

A GCP VPN firewall rule was created. An attacker might use this technique to block or open access to/from restricted areas.

## Goal

Access restricted resources.

## Response

Check if there were any network attempts that fit the created rule. Check the cloud identity activity before and after the rule creation.
