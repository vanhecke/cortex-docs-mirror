# An Azure Kubernetes Role-Binding or Cluster-Role-Binding was modified or deleted

ID: analytics/an-azure-kubernetes-role-binding-or-cluster-role-binding-was-modified-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Privilege Escalation (TA0004)
Data sources: Azure Audit Log
Modules: Cloud

An Azure Kubernetes Role-Binding or Cluster-Role-Binding was modified or deleted. This could indicate a security breach or malicious activity.

## Goal

Escalate privileges to gain access to restricted resources in Azure Kubernetes cluster.

## Response

Investigate which actions were made by the identity and identify any suspicious activity.* Review the Kubernetes configuration to identify any other changes.
