# Unusual Kubernetes dashboard communication from a pod

ID: analytics/unusual-kubernetes-dashboard-communication-from-a-pod
Severity: Low
Type: analytics_bioc
MITRE: Container and Resource Discovery (T1613)
Tactics: Discovery (TA0007)
Data sources: XDR Agent
Tags: Kubernetes - AGENT

The Kubernetes dashboard was accessed by an unusual pod within the environment.

## Goal

Usage of the Kubernetes dashboard to perform operations inside the cluster.

## Response

Check if there is an active attack against the Kubernetes cluster.

## Variation 1: Unusual Kubernetes dashboard communication from a new pod

Name: Unusual Kubernetes dashboard communication from a new pod
Severity: Informational
