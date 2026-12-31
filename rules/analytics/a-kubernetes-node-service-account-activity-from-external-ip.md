# A Kubernetes node service account activity from external IP
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Default Accounts (T1078.001)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-node-service-account-activity-from-external-ip

## Description

A Kubernetes node service account was seen operating from an external IP.

## Attacker's goals

Gain access to the Kubernetes cluster.

## Investigative actions

Determine which resources were accessed by the node service account. Investigate other actions made by the node service account.

## Variations (fields that differ from the rule above)

### A Kubernetes node service account was used outside the cluster
Sev: Low
