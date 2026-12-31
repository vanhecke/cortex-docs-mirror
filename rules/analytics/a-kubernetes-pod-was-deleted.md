# A Kubernetes Pod was deleted
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-pod-was-deleted

## Description

A Kubernetes Pod was deleted.

## Attacker's goals

Destroy data to interrupt cluster services and availability.

## Investigative actions

Check which Kubernetes Pods were deleted.
