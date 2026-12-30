# IAM policy version was created

ID: analytics/iam-policy-version-was-created
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity created an AWS-managed IAM policy version.

## Goal

Add additional cloud roles or permissions to maintain persistent access or escalate permissions.

## Response

Investigate any unusual activity originating from the suspected identity.
