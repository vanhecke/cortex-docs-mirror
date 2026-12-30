# IAM User added to an IAM group

ID: analytics/iam-user-added-to-an-iam-group
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

An IAM user was added to an IAM group.

## Goal

Add a user to a group to establish persistence or escalate privileges within a cloud account.

## Response

Identify the identity that executed the API call. Determine which IAM user was added to the group. Evaluate the group's permissions to determine their applicability to the IAM user.
