# Retrieval of kubelet credentials

ID: analytics/retrieval-of-kubelet-credentials
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics

A process retrieved kubelet credentials.

## Goal

Impersonate the node agent to gain control over the cluster.

## Response

Look for additional suspicious activities. Verify if the exposed credentials were used to access the API server. Investigate which operations were used against the Kubernetes cluster with the exposed credentials.

## Variation 1: Retrieval of kubelet credentials by an unusual process

Name: Retrieval of kubelet credentials by an unusual process
Severity: Low
