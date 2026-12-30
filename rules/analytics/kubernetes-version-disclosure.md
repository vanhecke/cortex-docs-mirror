# Kubernetes version disclosure

ID: analytics/kubernetes-version-disclosure
Severity: Informational
Type: analytics_bioc
MITRE: Container and Resource Discovery (T1613)
Tactics: Discovery (TA0007)
Data sources: XDR Agent
Tags: Kubernetes - AGENT

The Kubernetes API server was inquired about the Kubernetes version by a process from within a pod.

## Goal

Usage of the Kubernetes API server to disclose information about the Kubernetes environment.

## Response

Check if there is an active attack against the Kubernetes cluster.
