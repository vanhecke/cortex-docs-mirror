# A Kubernetes service account executed an unusual API call
Sev: Low
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-service-account-executed-an-unusual-api-call

## Description

A Kubernetes service account executed an unusual API call.

## Attacker's goals

Abuse a service account token to gain access to the Kubernetes cluster.

## Investigative actions

Verify whether the service account should be executing this API. Investigate other operations that were performed by the service account within the cluster.

## Variations (fields that differ from the rule above)

### A Kubernetes service account executed an API call on a first-seen resource

**Description:**
A Kubernetes service account executed an API call on a first-seen resource.

### A Kubernetes service account executed an API call on an unusual sensitive resource

**Description:**
A Kubernetes service account executed an API call on an unusual sensitive resource.

### A Kubernetes service account executed an unusual modification API call
Sev: Informational

**Description:**
A Kubernetes service account executed an unusual modification API call.

### A Kubernetes service account executed an API call on an unusual resource
Sev: Informational

**Description:**
A Kubernetes service account executed an API call on an unusual resource.
