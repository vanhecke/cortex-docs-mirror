# IAM role was created

ID: analytics/iam-role-was-created
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud

An IAM role was created.

## Goal

Add additional cloud roles or permissions to maintain persistent access or escalate permissions.

## Response

Investigate any unusual activity originating from the suspected identity or role.

## Variation 1: IAM role was created with anomalous indicators

Name: IAM role was created with anomalous indicators
Severity: Medium
