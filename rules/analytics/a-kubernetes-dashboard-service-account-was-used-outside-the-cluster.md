# A Kubernetes dashboard service account was used outside the cluster

ID: analytics/a-kubernetes-dashboard-service-account-was-used-outside-the-cluster
Severity: Medium
Type: analytics_bioc
MITRE: External Remote Services (T1133)
Tactics: Initial Access (TA0001)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes dashboard service account was successfully used externally of the Kubernetes environment, which may indicate that the dashboard is exposed to the internet and does not require authentication.

## Goal

Gain initial access to the Kubernetes cluster.

## Response

Determine which Kubernetes resources were accessed through the dashboard. Check whether any changes were made to the Kubernetes cluster.

## Variation 1: A Kubernetes dashboard service account was unsuccessfully used outside the cluster

Name: A Kubernetes dashboard service account was unsuccessfully used outside the cluster
Severity: Low
Description: A Kubernetes dashboard service account was successfully used externally of the Kubernetes environment, which may indicate that the dashboard is exposed to the internet and does not require authentication. The operation was unsuccessful.
