# A Kubernetes dashboard service account was used outside the cluster
Sev: Medium
Tactic: Initial Access (TA0001)
Tech: External Remote Services (T1133)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-dashboard-service-account-was-used-outside-the-cluster

## Description

A Kubernetes dashboard service account was successfully used externally of the Kubernetes environment, which may indicate that the dashboard is exposed to the internet and does not require authentication.

## Attacker's goals

Gain initial access to the Kubernetes cluster.

## Investigative actions

Determine which Kubernetes resources were accessed through the dashboard. Check whether any changes were made to the Kubernetes cluster.

## Variations (fields that differ from the rule above)

### A Kubernetes dashboard service account was unsuccessfully used outside the cluster
Sev: Low

**Description:**
A Kubernetes dashboard service account was successfully used externally of the Kubernetes environment, which may indicate that the dashboard is exposed to the internet and does not require authentication. The operation was unsuccessful.
