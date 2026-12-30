# A Kubernetes namespace was created or deleted

ID: analytics/a-kubernetes-namespace-was-created-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading (T1036)
Tactics: Stealth (TA0005)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes namespace was created or deleted.

## Goal

Manipulating namespace name to make it appear legitimate or benign.

## Response

Check which changes were made to the Kubernetes namespace.
