# A Kubernetes ConfigMap was created or deleted

ID: analytics/a-kubernetes-configmap-was-created-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes ConfigMap was created or deleted.

## Goal

Maintain persistence using valid credentials.

## Response

Check which changes were made to the Kubernetes ConfigMap.
