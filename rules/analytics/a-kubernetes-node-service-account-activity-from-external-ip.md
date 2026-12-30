# A Kubernetes node service account activity from external IP

ID: analytics/a-kubernetes-node-service-account-activity-from-external-ip
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Default Accounts (T1078.001)
Tactics: Initial Access (TA0001)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes node service account was seen operating from an external IP.

## Goal

Gain access to the Kubernetes cluster.

## Response

Determine which resources were accessed by the node service account. Investigate other actions made by the node service account.

## Variation 1: A Kubernetes node service account was used outside the cluster

Name: A Kubernetes node service account was used outside the cluster
Severity: Low
