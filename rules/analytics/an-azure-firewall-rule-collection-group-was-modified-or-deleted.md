# An Azure Firewall rule collection group was modified or deleted

ID: analytics/an-azure-firewall-rule-collection-group-was-modified-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
Tactics: Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud

An Azure Firewall rule collection group was modified or deleted. This could indicate a malicious actor attempting to bypass security measures.

## Goal

Bypass security measures to gain access to cloud resources.

## Response

Check the Azure Firewall rule collection group to identify the modified or deleted rules.
