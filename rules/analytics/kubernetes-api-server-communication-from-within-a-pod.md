# Kubernetes API server communication from within a pod

ID: analytics/kubernetes-api-server-communication-from-within-a-pod
Severity: Informational
Type: analytics_bioc
MITRE: Container and Resource Discovery (T1613)
Tactics: Discovery (TA0007)
Data sources: XDR Agent
Tags: Kubernetes - AGENT

The Kubernetes API server was accessed from within a pod.

## Goal

Usage of the Kubernetes API server to perform operations inside the cluster.

## Response

Check if there is an active attack against the Kubernetes cluster.

## Variation 1: Unusual Kubernetes API server communication from within a pod performed by curl process

Name: Unusual Kubernetes API server communication from within a pod performed by curl process
Severity: Medium

## Variation 2: Unusual Kubernetes API server communication from within a pod

Name: Unusual Kubernetes API server communication from within a pod
Severity: Low
