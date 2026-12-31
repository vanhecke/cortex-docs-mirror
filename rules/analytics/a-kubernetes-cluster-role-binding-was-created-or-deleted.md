# A Kubernetes cluster role binding was created or deleted
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Account Manipulation: Additional Container Cluster Roles (T1098.006)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-cluster-role-binding-was-created-or-deleted

## Description

A Kubernetes cluster role binding was created or deleted.

## Attacker's goals

Escalate privileges to gain access to restricted resources in the Kubernetes cluster.

## Investigative actions

Check which changes were made to the Kubernetes cluster role binding.
