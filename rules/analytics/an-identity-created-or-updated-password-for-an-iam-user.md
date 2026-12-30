# An identity created or updated password for an IAM user

ID: analytics/an-identity-created-or-updated-password-for-an-iam-user
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

An identity created or updated an AWS console password for an IAM user.

## Goal

Escalate privileges, maintain persistence in cloud environments.

## Response

Verify whether the identity should be making this action. Examine what additional API calls were made by the identity.

## Variation 1: A suspicious identity created or updated password for an IAM user

Name: A suspicious identity created or updated password for an IAM user
Severity: Low
