# Kubernetes service account activity outside the cluster

ID: analytics/kubernetes-service-account-activity-outside-the-cluster
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Default Accounts (T1078.001)
Tactics: Initial Access (TA0001)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API, Non-Human Identity Analytics

A service account user successfully invoked API calls outside the Kubernetes cluster.

## Goal

Gain access to the Kubernetes cluster.

## Response

Determine which Kubernetes resources were accessed using the service account. Verify whether the service account token was exposed.

## Variation 1: Unusual Kubernetes service account activity outside the cluster

Name: Unusual Kubernetes service account activity outside the cluster
Severity: Low

## Variation 2: Kubernetes service account activity outside the cluster from non-cloud IP

Name: Kubernetes service account activity outside the cluster from non-cloud IP
Severity: Low
