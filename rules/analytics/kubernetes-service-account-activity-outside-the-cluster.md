# Kubernetes service account activity outside the cluster
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Default Accounts (T1078.001)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/kubernetes-service-account-activity-outside-the-cluster

## Description

A service account user successfully invoked API calls outside the Kubernetes cluster.

## Attacker's goals

Gain access to the Kubernetes cluster.

## Investigative actions

Determine which Kubernetes resources were accessed using the service account. Verify whether the service account token was exposed.

## Variations (fields that differ from the rule above)

### Unusual Kubernetes service account activity outside the cluster
Sev: Low

### Kubernetes service account activity outside the cluster from non-cloud IP
Sev: Low
