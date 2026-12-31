# Kubernetes admission controller activity
Sev: Informational
Tactic: Persistence (TA0003); Credential Access (TA0006)
Tech: Valid Accounts (T1078); Unsecured Credentials: Container API (T1552.007)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/kubernetes-admission-controller-activity

## Description

A Kubernetes admission controller has been created or modified.

## Attacker's goals

Intercept the requests to the Kubernetes API sever, records secrets, and other sensitive information. Modify requests to the Kubernetes API sever.

## Investigative actions

Verify whether the identity should use Kubernetes admission controllers. Examine the role of the Kubernetes admission controller and its intended function. Investigate other operations that were performed by the identity within the cluster.

## Variations (fields that differ from the rule above)

### Kubernetes validating admission controller was used in the organization for the first time
Sev: Low

**Description:**
A validating Kubernetes admission controller has been created or modified.

### Kubernetes mutating admission controller was used in the organization for the first time
Sev: Medium

**Description:**
A mutating Kubernetes admission controller has been created or modified.

### Kubernetes validating admission controller was used in the cluster for the first time
Sev: Low

**Description:**
A validating Kubernetes admission controller has been created or modified.

### Kubernetes mutating admission controller was used in the cluster for the first time
Sev: Medium

**Description:**
A mutating Kubernetes admission controller has been created or modified.
