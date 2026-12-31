# IAM role was created
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/iam-role-was-created

## Description

An IAM role was created.

## Attacker's goals

Add additional cloud roles or permissions to maintain persistent access or escalate permissions.

## Investigative actions

Investigate any unusual activity originating from the suspected identity or role.

## Variations (fields that differ from the rule above)

### IAM role was created with anomalous indicators
Sev: Medium
