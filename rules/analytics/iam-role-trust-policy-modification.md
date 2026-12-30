# IAM role trust policy modification

ID: analytics/iam-role-trust-policy-modification
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity updated the trust policy of an AWS IAM role.

## Goal

Add additional cloud roles or permissions to maintain persistent access or escalate permissions.

## Response

Investigate any unusual activity originating from the suspected identity.
