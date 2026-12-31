# Kubernetes network policy modification
Sev: Informational
Tactic: Impact (TA0040)
Tech: Network Denial of Service (T1498)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/kubernetes-network-policy-modification

## Description

A change has been made to the network policies of a Kubernetes cluster.

## Attacker's goals

Gain access to the network infrastructure.* Gain access to sensitive data.* Gain access to Kubernetes resources.

## Investigative actions

Investigate the Kubernetes Network Policy to identify the changes made.* Verify whether the identity should be making this action.
