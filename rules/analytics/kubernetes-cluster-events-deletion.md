# Kubernetes cluster events deletion

ID: analytics/kubernetes-cluster-events-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

Kubernetes cluster events deletion.

## Goal

Adversaries may delete Kubernetes events to avoid possible detection.

## Response

Check whether these changes are expected.
