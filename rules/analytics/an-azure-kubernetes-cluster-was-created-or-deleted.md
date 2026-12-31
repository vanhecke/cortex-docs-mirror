# An Azure Kubernetes Cluster was created or deleted
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-kubernetes-cluster-was-created-or-deleted

## Description

An Azure Kubernetes Cluster was created or deleted.

## Attacker's goals

Leverage access to Azure Kubernetes to disrupt or damage the organization's infrastructure.

## Investigative actions

Verify whether the identity is authorized to perform this action. Investigate any suspicious activity initiated by the identity.
