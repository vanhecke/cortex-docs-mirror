# An Azure Kubernetes Role or Cluster-Role was modified

ID: analytics/an-azure-kubernetes-role-or-cluster-role-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Privilege Escalation (TA0004)
Data sources: Azure Audit Log
Modules: Cloud

An Azure Kubernetes Role or Cluster-Role was modified or deleted. This could indicate malicious activity and should be investigated.

## Goal

Escalate privileges to gain access to restricted resources in Azure Kubernetes cluster.

## Response

Review the role or ClusterRole changes made by the identity. Determine whether the identity is authorized to perform these actions.
