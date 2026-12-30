# Kubernetes network policy modification

ID: analytics/kubernetes-network-policy-modification
Severity: Informational
Type: analytics_bioc
MITRE: Network Denial of Service (T1498)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A change has been made to the network policies of a Kubernetes cluster.

## Goal

Gain access to the network infrastructure.* Gain access to sensitive data.* Gain access to Kubernetes resources.

## Response

Investigate the Kubernetes Network Policy to identify the changes made.* Verify whether the identity should be making this action.
