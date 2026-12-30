# A Kubernetes service account has enumerated its permissions

ID: analytics/a-kubernetes-service-account-has-enumerated-its-permissions
Severity: Informational
Type: analytics_bioc
MITRE: Container and Resource Discovery (T1613)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes service account has enumerated its permissions using the self subject review API.

## Goal

Discover permissions to the Kubernetes cluster.

## Response

Determine the scope of the Kubernetes service account permissions. Review additional activity of the Kubernetes service account.

## Variation 1: Suspicious permission enumeration by a Kubernetes service account

Name: Suspicious permission enumeration by a Kubernetes service account
Severity: Low

## Variation 2: A Kubernetes service account attempted to enumerate its permissions

Name: A Kubernetes service account attempted to enumerate its permissions
Severity: Low
Description: A Kubernetes service account has attempted to enumerate its permissions using the self subject review API.
