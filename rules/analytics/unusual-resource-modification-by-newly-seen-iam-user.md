# Unusual resource modification by newly seen IAM user
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004); Impact (TA0040)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Data Destruction (T1485)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: OCI Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-resource-modification-by-newly-seen-iam-user

## Description

A cloud resource was modified by a newly seen IAM user.

## Attacker's goals

Leverage access to manipulate cloud infrastructure.

## Investigative actions

Examine which resources were affected and how. Investigate any unusual activity originating from the identity.

## Variations (fields that differ from the rule above)

### Unusual Kubernetes resource modification by newly seen IAM user

### Unusual IAM resource modification by newly seen IAM user
Sev: Low
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098)

### Unusual resource modification by newly seen IAM user from an uncommon IP
Sev: Low
