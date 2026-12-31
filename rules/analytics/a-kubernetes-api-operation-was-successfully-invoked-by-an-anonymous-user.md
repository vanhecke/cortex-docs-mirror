# A Kubernetes API operation was successfully invoked by an anonymous user
Sev: Medium
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Default Accounts (T1078.001)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-api-operation-was-successfully-invoked-by-an-anonymous-user

## Description

An unauthenticated user successfully invoked API calls within the Kubernetes cluster.

## Attacker's goals

Gain initial access to a Kubernetes cluster.

## Investigative actions

Determine which resources were accessed anonymously. Verify whether the affected resource should be accessed by unauthenticated users.

## Variations (fields that differ from the rule above)

### A Kubernetes API operation was successfully invoked by an anonymous user outside the cluster
Sev: High
