# IAM policy default version was changed

ID: analytics/iam-policy-default-version-was-changed
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity set the specified version of an AWS IAM policy as the policy's default.

## Goal

Add additional cloud roles or permissions to maintain persistent access or escalate permissions.

## Response

Investigate any unusual activity originating from the suspected identity.
