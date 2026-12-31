# An Azure Kubernetes Role-Binding or Cluster-Role-Binding was modified or deleted
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Valid Accounts (T1078)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-kubernetes-role-binding-or-cluster-role-binding-was-modified-or-deleted

## Description

An Azure Kubernetes Role-Binding or Cluster-Role-Binding was modified or deleted. This could indicate a security breach or malicious activity.

## Attacker's goals

Escalate privileges to gain access to restricted resources in Azure Kubernetes cluster.

## Investigative actions

Investigate which actions were made by the identity and identify any suspicious activity.* Review the Kubernetes configuration to identify any other changes.
