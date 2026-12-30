# An identity attached an administrative policy to an IAM user or role

ID: analytics/an-identity-attached-an-administrative-policy-to-an-iam-user-or-role
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

An identity attached an administrative policy to an IAM user or role.

## Goal

Escalate privileges in cloud environments.

## Response

Confirm whether this activity was intentional. Check for other API calls that were executed by the identity. Look for any suspicious behavior from the IAM user or role to whom the administrative policy was attached.

## Variation 1: An identity attached an administrative policy to itself

Name: An identity attached an administrative policy to itself
Severity: Medium

## Variation 2: An identity failed to attach an administrative policy to an IAM user or role

Name: An identity failed to attach an administrative policy to an IAM user or role
Severity: Medium

## Variation 3: A suspicious identity attached an administrative policy to an IAM user/role

Name: A suspicious identity attached an administrative policy to an IAM user/role
Severity: Low
