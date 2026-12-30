# An identity accessed Azure Kubernetes Secrets

ID: analytics/an-identity-accessed-azure-kubernetes-secrets
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: Azure Audit Log
Modules: Cloud

An identity has accessed or attempted to access Azure Kubernetes secrets or Config Objects.

## Goal

Extract Kubernetes secrets to gain access to restricted resources in the cluster.

## Response

Verify whether the identity should be making this action.* Check for any suspicious activity initiated by the identity.
