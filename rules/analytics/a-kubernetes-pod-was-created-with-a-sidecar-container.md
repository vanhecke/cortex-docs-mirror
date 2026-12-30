# A Kubernetes Pod was created with a sidecar container

ID: analytics/a-kubernetes-pod-was-created-with-a-sidecar-container
Severity: Informational
Type: analytics_bioc
MITRE: Deploy Container (T1610)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes Pod was created with a sidecar container.

## Goal

Deploy a container into an environment to facilitate execution.

## Response

Check which changes were made to the Kubernetes deployment.
