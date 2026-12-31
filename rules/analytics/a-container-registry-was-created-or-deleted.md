# A container registry was created or deleted
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-container-registry-was-created-or-deleted

## Description

A container registry was created or deleted.

## Attacker's goals

Gain access to sensitive data stored in the container registry.* Modify or delete existing data in the container registry.

## Investigative actions

Check the activity logs to determine what was created or removed.
