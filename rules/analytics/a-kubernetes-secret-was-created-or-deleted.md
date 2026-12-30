# A Kubernetes secret was created or deleted

ID: analytics/a-kubernetes-secret-was-created-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Container API (T1552.007)
Tactics: Credential Access (TA0006)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes secret was created or deleted.

## Goal

Obtain Kubernetes secrets to access restricted information.

## Response

Check which changes were made to the Kubernetes secret.
