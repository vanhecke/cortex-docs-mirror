# A Kubernetes cluster role binding was created or deleted

ID: analytics/a-kubernetes-cluster-role-binding-was-created-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Container Cluster Roles (T1098.006)
Tactics: Privilege Escalation (TA0004)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes cluster role binding was created or deleted.

## Goal

Escalate privileges to gain access to restricted resources in the Kubernetes cluster.

## Response

Check which changes were made to the Kubernetes cluster role binding.
