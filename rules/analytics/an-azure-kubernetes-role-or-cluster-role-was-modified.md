# An Azure Kubernetes Role or Cluster-Role was modified
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Valid Accounts (T1078)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-kubernetes-role-or-cluster-role-was-modified

## Description

An Azure Kubernetes Role or Cluster-Role was modified or deleted. This could indicate malicious activity and should be investigated.

## Attacker's goals

Escalate privileges to gain access to restricted resources in Azure Kubernetes cluster.

## Investigative actions

Review the role or ClusterRole changes made by the identity. Determine whether the identity is authorized to perform these actions.
