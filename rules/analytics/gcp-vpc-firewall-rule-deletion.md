# GCP VPC Firewall Rule Deletion

ID: analytics/gcp-vpc-firewall-rule-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
Tactics: Defense Impairment (TA0112)
Data sources: Gcp Audit Log
Modules: Cloud

A GCP VPC firewall rule was deleted. An attacker might use this technique to access restricted resources.

## Goal

Access restricted resources.

## Response

Check if there were any network attempts that fit the deleted rule. Check The cloud identity activity prior/after to the rule deletion.
