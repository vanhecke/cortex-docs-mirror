# A Kubernetes role binding was created or deleted

ID: analytics/a-kubernetes-role-binding-was-created-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Container Cluster Roles (T1098.006)
Tactics: Privilege Escalation (TA0004)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes role binding was created or deleted.

## Goal

Obtain Kubernetes secrets to access restricted information.

## Response

Check which changes were made to the Kubernetes secret.
