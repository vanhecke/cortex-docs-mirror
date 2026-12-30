# A Kubernetes cluster was created or deleted

ID: analytics/a-kubernetes-cluster-was-created-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes cluster was created or deleted.

## Goal

Leverage access to manipulate the Kubernetes infrastructure.

## Response

Check which changes were made to the Kubernetes cluster and whether they are expected.
