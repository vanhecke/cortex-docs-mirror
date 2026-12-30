# An Azure Kubernetes Service Account was modified or deleted

ID: analytics/an-azure-kubernetes-service-account-was-modified-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

An Azure Kubernetes Service Account was modified or deleted.

## Goal

Gain access to privileged resources using Kubernetes Service Account.

## Response

Verify whether the identity should be making this action.* Check the Kubernetes cluster for any suspicious activity initiated by the identity.* Check if any other service accounts have been modified or deleted.
