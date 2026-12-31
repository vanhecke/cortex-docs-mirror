# A Kubernetes service account has enumerated its permissions
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Container and Resource Discovery (T1613)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-service-account-has-enumerated-its-permissions

## Description

A Kubernetes service account has enumerated its permissions using the self subject review API.

## Attacker's goals

Discover permissions to the Kubernetes cluster.

## Investigative actions

Determine the scope of the Kubernetes service account permissions. Review additional activity of the Kubernetes service account.

## Variations (fields that differ from the rule above)

### Suspicious permission enumeration by a Kubernetes service account
Sev: Low

### A Kubernetes service account attempted to enumerate its permissions
Sev: Low

**Description:**
A Kubernetes service account has attempted to enumerate its permissions using the self subject review API.
