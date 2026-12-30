# A Kubernetes service account executed an unusual API call

ID: analytics/a-kubernetes-service-account-executed-an-unusual-api-call
Severity: Low
Type: analytics_bioc
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes service account executed an unusual API call.

## Goal

Abuse a service account token to gain access to the Kubernetes cluster.

## Response

Verify whether the service account should be executing this API. Investigate other operations that were performed by the service account within the cluster.

## Variation 1: A Kubernetes service account executed an API call on a first-seen resource

Name: A Kubernetes service account executed an API call on a first-seen resource
Description: A Kubernetes service account executed an API call on a first-seen resource.

## Variation 2: A Kubernetes service account executed an API call on an unusual sensitive resource

Name: A Kubernetes service account executed an API call on an unusual sensitive resource
Description: A Kubernetes service account executed an API call on an unusual sensitive resource.

## Variation 3: A Kubernetes service account executed an unusual modification API call

Name: A Kubernetes service account executed an unusual modification API call
Severity: Informational
Description: A Kubernetes service account executed an unusual modification API call.

## Variation 4: A Kubernetes service account executed an API call on an unusual resource

Name: A Kubernetes service account executed an API call on an unusual resource
Severity: Informational
Description: A Kubernetes service account executed an API call on an unusual resource.
