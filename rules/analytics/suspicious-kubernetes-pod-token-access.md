# Suspicious Kubernetes pod token access

ID: analytics/suspicious-kubernetes-pod-token-access
Severity: Medium
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics, Kubernetes Sensitive File Access Analytics

A Kubernetes pod has accessed the access token of another pod. This could indicate potential unauthorized access or a security breach within the cluster.

## Goal

Gain access to the Kubernetes environment.

## Response

Look for additional suspicious activities. Verify if the exposed credentials were used to access the API server. Investigate which operations were used against the Kubernetes cluster with the exposed credentials.

## Variation 1: Suspicious Kubernetes pod token access via remote access

Name: Suspicious Kubernetes pod token access via remote access
Severity: High

## Variation 2: Suspicious Kubernetes pod token access by an unusual pod

Name: Suspicious Kubernetes pod token access by an unusual pod
Severity: High

## Variation 3: Suspicious Kubernetes pod token access by an unusual process

Name: Suspicious Kubernetes pod token access by an unusual process
