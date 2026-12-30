# Suspicious access to Kubernetes API with kubelet credentials

ID: analytics/suspicious-access-to-kubernetes-api-with-kubelet-credentials
Severity: Low
Type: analytics
MITRE: Data from Cloud Storage (T1530), Automated Exfiltration (T1020)
Tactics: Exfiltration (TA0010), Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response

A combination of signals has been detected indicating that kubelet credentials were used inside a pod to access the Kubernetes API. This activity suggests an attempt to escalate privileges or move laterally within the cluster.

## Goal

Usage of the Kubernetes API server to perform operations inside the cluster.

## Response

Check if there is an active attack against the Kubernetes cluster.

## Variation 1: Suspicious access to Kubernetes API with kubelet credentials from unusual pod

Name: Suspicious access to Kubernetes API with kubelet credentials from unusual pod
Severity: Medium
