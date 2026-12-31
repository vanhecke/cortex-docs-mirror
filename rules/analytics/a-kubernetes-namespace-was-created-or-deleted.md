# A Kubernetes namespace was created or deleted
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Masquerading (T1036)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-namespace-was-created-or-deleted

## Description

A Kubernetes namespace was created or deleted.

## Attacker's goals

Manipulating namespace name to make it appear legitimate or benign.

## Investigative actions

Check which changes were made to the Kubernetes namespace.
