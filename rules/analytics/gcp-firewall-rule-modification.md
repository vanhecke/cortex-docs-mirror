# GCP Firewall Rule Modification

ID: analytics/gcp-firewall-rule-modification
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
Tactics: Defense Impairment (TA0112)
Data sources: Gcp Audit Log
Modules: Cloud

A GCP firewall rule was modified. An attacker might use this technique to access restricted resources.

## Goal

Access restricted resources.

## Response

Check if there were any network attempts that fit the deleted rule. Check The cloud identity activity prior/after to the rule deletion.
