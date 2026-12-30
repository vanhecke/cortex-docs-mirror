# Execution of command from within a Kubernetes pod using kubelet credentials

ID: analytics/execution-of-command-from-within-a-kubernetes-pod-using-kubelet-credentials
Severity: Low
Type: analytics_bioc
MITRE: Access Token Manipulation (T1134)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent
Tags: Kubernetes - AGENT

A command was executed from within a Kubernetes pod using Kubelet credentials. This activity allows an attacker to impersonate the node and perform privileged operations against the cluster API.

## Goal

Usage of the Kubernetes API server to perform operations inside the cluster.

## Response

Check if there is an active attack against the Kubernetes cluster.

## Variation 1: Unusual execution of command from within a Kubernetes pod using kubelet credentials

Name: Unusual execution of command from within a Kubernetes pod using kubelet credentials
Severity: Medium
