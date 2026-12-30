# IAM user added to a group with recently granted administrative permissions

ID: analytics/iam-user-added-to-a-group-with-recently-granted-administrative-permissions
Severity: Low
Type: analytics
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003), Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity granted administrative permissions to an IAM group and added an IAM user to the same group within a short time frame.

## Goal

Escalate privileges in cloud environments by granting administrative permissions through IAM group membership.

## Response

Confirm whether granting administrative permissions to the group was intentional. Verify whether the IAM user should be a member of the group. Check for other API calls executed by the identity and by the IAM user added to the group.

## Variation 1: Suspicious addition of an IAM user to a group with recently granted administrative permissions

Name: Suspicious addition of an IAM user to a group with recently granted administrative permissions
Severity: Medium
Description: An identity performing suspicious activity granted administrative permissions to an IAM group and added an IAM user to the same group within a short time frame.

## Variation 2: An identity added itself to a group with recently granted administrative permissions

Name: An identity added itself to a group with recently granted administrative permissions
Severity: Medium
