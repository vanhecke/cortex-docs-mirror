# Denied API call by a Kubernetes service account

ID: analytics/denied-api-call-by-a-kubernetes-service-account
Severity: Informational
Type: analytics_bioc
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes service account API call was denied.

## Goal

Gain access to the Kubernetes cluster.

## Response

Check whether the service account should be making this API call. Check service account's activity, including additional executed API calls.

## Variation 1: Denied API call by Kubernetes service account for the first time in the cluster

Name: Denied API call by Kubernetes service account for the first time in the cluster
Severity: Low

## Variation 2: Suspicious denied API call by a Kubernetes service account

Name: Suspicious denied API call by a Kubernetes service account
