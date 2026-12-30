# IAM inline policy was added to role

ID: analytics/iam-inline-policy-was-added-to-role
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity added an AWS IAM inline policy to an IAM role.

## Goal

Add additional cloud roles or permissions to maintain persistent access or escalate permissions.

## Response

Investigate any unusual activity originating from the suspected identity.

## Variation 1: IAM inline admin policy was added to role

Name: IAM inline admin policy was added to role
Severity: Low
Description: A cloud identity added an AWS IAM inline admin policy to an IAM role.

## Variation 2: Suspicious addition of an IAM inline policy to a role

Name: Suspicious addition of an IAM inline policy to a role
Severity: Medium
Description: An AWS IAM inline policy was added to an IAM role by an identity performing suspicious activity.

## Variation 3: IAM inline policy was added to role with anomalous indicators

Name: IAM inline policy was added to role with anomalous indicators
Severity: Medium
