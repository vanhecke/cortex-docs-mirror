# A Kubernetes service was created or deleted
Sev: Informational
Tactic: Impact (TA0040)
Tech: Network Denial of Service (T1498)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-service-was-created-or-deleted

## Description

A Kubernetes service was created or deleted.

## Attacker's goals

Attackers may attempt to perform denial-of-service attacks to make services unavailable.

## Investigative actions

Check which changes were made to the Kubernetes service.
