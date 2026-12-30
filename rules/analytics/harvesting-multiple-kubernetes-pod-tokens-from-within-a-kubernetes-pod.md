# Harvesting multiple Kubernetes pod tokens from within a Kubernetes pod

ID: analytics/harvesting-multiple-kubernetes-pod-tokens-from-within-a-kubernetes-pod
Severity: Medium
Type: analytics
MITRE: Unsecured Credentials (T1552), Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics, Kubernetes Sensitive File Access Analytics

A process within a Kubernetes pod accessed the service account tokens of multiple other pods by traversing the host filesystem.

## Goal

Harvest service account tokens from other pods to impersonate their identities and perform lateral movement or privilege escalation within the Kubernetes cluster.

## Response

Verify if the pod has a legitimate reason for a hostPath mount. Check if the harvested tokens were used to access the Kubernetes API server. Investigate which operations were performed with the stolen credentials. Look for additional suspicious activities from the same pod.

## Variation 1: Harvesting multiple Kubernetes pod tokens from within a Kubernetes pod via an interactive shell

Name: Harvesting multiple Kubernetes pod tokens from within a Kubernetes pod via an interactive shell
Severity: High
