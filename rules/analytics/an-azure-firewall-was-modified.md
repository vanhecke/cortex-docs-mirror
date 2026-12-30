# An Azure Firewall was modified

ID: analytics/an-azure-firewall-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
Tactics: Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud

An Azure Firewall was modified or deleted. This may indicate a security risk.

## Goal

Bypass security measures.

## Response

Verify whether the identity should be making this action. Check what changes were made to Azure Firewall.
