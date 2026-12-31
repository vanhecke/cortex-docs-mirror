# Denied API call by a Kubernetes service account
Sev: Informational
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/denied-api-call-by-a-kubernetes-service-account

## Description

A Kubernetes service account API call was denied.

## Attacker's goals

Gain access to the Kubernetes cluster.

## Investigative actions

Check whether the service account should be making this API call. Check service account's activity, including additional executed API calls.

## Variations (fields that differ from the rule above)

### Denied API call by Kubernetes service account for the first time in the cluster
Sev: Low

### Suspicious denied API call by a Kubernetes service account
