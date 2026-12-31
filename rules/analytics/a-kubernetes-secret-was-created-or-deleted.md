# A Kubernetes secret was created or deleted
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Container API (T1552.007)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-secret-was-created-or-deleted

## Description

A Kubernetes secret was created or deleted.

## Attacker's goals

Obtain Kubernetes secrets to access restricted information.

## Investigative actions

Check which changes were made to the Kubernetes secret.
