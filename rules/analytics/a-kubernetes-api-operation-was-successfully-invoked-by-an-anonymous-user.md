# A Kubernetes API operation was successfully invoked by an anonymous user

ID: analytics/a-kubernetes-api-operation-was-successfully-invoked-by-an-anonymous-user
Severity: Medium
Type: analytics_bioc
MITRE: Valid Accounts: Default Accounts (T1078.001)
Tactics: Initial Access (TA0001)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

An unauthenticated user successfully invoked API calls within the Kubernetes cluster.

## Goal

Gain initial access to a Kubernetes cluster.

## Response

Determine which resources were accessed anonymously. Verify whether the affected resource should be accessed by unauthenticated users.

## Variation 1: A Kubernetes API operation was successfully invoked by an anonymous user outside the cluster

Name: A Kubernetes API operation was successfully invoked by an anonymous user outside the cluster
Severity: High
