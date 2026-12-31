# Kubernetes cluster events deletion
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/kubernetes-cluster-events-deletion

## Description

Kubernetes cluster events deletion.

## Attacker's goals

Adversaries may delete Kubernetes events to avoid possible detection.

## Investigative actions

Check whether these changes are expected.
