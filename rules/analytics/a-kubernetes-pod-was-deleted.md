# A Kubernetes Pod was deleted

ID: analytics/a-kubernetes-pod-was-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes Pod was deleted.

## Goal

Destroy data to interrupt cluster services and availability.

## Response

Check which Kubernetes Pods were deleted.
