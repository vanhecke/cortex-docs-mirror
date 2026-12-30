# An Azure Network Security Group was modified

ID: analytics/an-azure-network-security-group-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud

An Azure Network Security Group was modified or deleted. This could indicate malicious activity or a misconfiguration.

## Goal

Bypass security measures to gain access to cloud resources.

## Response

Check the network security settings of the Azure account to identify any recent changes.
