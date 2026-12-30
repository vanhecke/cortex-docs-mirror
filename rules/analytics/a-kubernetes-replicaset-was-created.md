# A Kubernetes ReplicaSet was created

ID: analytics/a-kubernetes-replicaset-was-created
Severity: Informational
Type: analytics_bioc
MITRE: Deploy Container (T1610)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes ReplicaSet was created.

## Goal

Deploy a container into an environment to facilitate execution.

## Response

Check which changes were made to the Kubernetes ReplicaSet.
