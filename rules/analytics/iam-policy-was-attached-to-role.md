# IAM policy was attached to role

ID: analytics/iam-policy-was-attached-to-role
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

An AWS IAM policy was attached to this role.

## Goal

Add additional cloud roles or permissions to maintain persistent access or escalate privileges.

## Response

Review affected role attributes and permissions.* Investigate any suspicious activities related to the identity and the role.

## Variation 1: Administrative IAM policy was attached to role

Name: Administrative IAM policy was attached to role
