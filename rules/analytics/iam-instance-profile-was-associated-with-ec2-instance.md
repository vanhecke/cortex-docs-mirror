# IAM instance profile was associated with EC2 instance

ID: analytics/iam-instance-profile-was-associated-with-ec2-instance
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

An AWS IAM instance profile was associated with EC2 instance.

## Goal

Add additional cloud roles or permissions to maintain persistent access or escalate privileges.

## Response

Review affected role attributes and permissions.* Investigate any suspicious activities related to the identity and the role.
