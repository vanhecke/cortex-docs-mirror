# A container registry was created or deleted

ID: analytics/a-container-registry-was-created-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A container registry was created or deleted.

## Goal

Gain access to sensitive data stored in the container registry.* Modify or delete existing data in the container registry.

## Response

Check the activity logs to determine what was created or removed.
