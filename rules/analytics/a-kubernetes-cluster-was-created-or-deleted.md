# A Kubernetes cluster was created or deleted
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-cluster-was-created-or-deleted

## Description

A Kubernetes cluster was created or deleted.

## Attacker's goals

Leverage access to manipulate the Kubernetes infrastructure.

## Investigative actions

Check which changes were made to the Kubernetes cluster and whether they are expected.
