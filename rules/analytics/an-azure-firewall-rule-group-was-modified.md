# An Azure firewall rule group was modified

ID: analytics/an-azure-firewall-rule-group-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
Tactics: Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud

An Azure firewall rule group was modified or deleted.

## Goal

Bypass security controls to gain access to restricted resources within the Azure cloud environment.

## Response

Check the Azure Firewall rule configuration to identify the changes made. Verify whether the identity should be making this action.
