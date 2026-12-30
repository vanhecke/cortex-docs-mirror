# An Azure Kubernetes Cluster was created or deleted

ID: analytics/an-azure-kubernetes-cluster-was-created-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: Azure Audit Log
Modules: Cloud

An Azure Kubernetes Cluster was created or deleted.

## Goal

Leverage access to Azure Kubernetes to disrupt or damage the organization's infrastructure.

## Response

Verify whether the identity is authorized to perform this action. Investigate any suspicious activity initiated by the identity.
