# IAM inline policy was added to user

ID: analytics/iam-inline-policy-was-added-to-user
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity added an AWS IAM inline policy to an IAM user.

## Goal

Add additional cloud roles or permissions to maintain persistent access or escalate permissions.

## Response

Investigate any unusual activity originating from the suspected identity.

## Variation 1: IAM inline admin policy was added to user

Name: IAM inline admin policy was added to user
Severity: Medium
Description: A cloud identity added an AWS IAM inline admin policy to an IAM user.

## Variation 2: Suspicious addition of an IAM inline policy to a user

Name: Suspicious addition of an IAM inline policy to a user
Severity: Medium
Description: An AWS IAM inline policy was added to an IAM user by an identity performing suspicious activity.

## Variation 3: IAM inline policy was added to user with anomalous indicators

Name: IAM inline policy was added to user with anomalous indicators
Severity: Medium
