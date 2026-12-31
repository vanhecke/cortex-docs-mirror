# A Kubernetes role binding was created or deleted
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Account Manipulation: Additional Container Cluster Roles (T1098.006)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-role-binding-was-created-or-deleted

## Description

A Kubernetes role binding was created or deleted.

## Attacker's goals

Obtain Kubernetes secrets to access restricted information.

## Investigative actions

Check which changes were made to the Kubernetes secret.
