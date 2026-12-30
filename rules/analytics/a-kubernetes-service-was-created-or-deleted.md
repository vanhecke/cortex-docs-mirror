# A Kubernetes service was created or deleted

ID: analytics/a-kubernetes-service-was-created-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Network Denial of Service (T1498)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes service was created or deleted.

## Goal

Attackers may attempt to perform denial-of-service attacks to make services unavailable.

## Response

Check which changes were made to the Kubernetes service.
