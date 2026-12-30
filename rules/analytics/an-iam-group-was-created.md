# An IAM group was created

ID: analytics/an-iam-group-was-created
Severity: Informational
Type: analytics_bioc
MITRE: Create Account (T1136)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

An IAM group was created.

## Goal

Gain persistence through an IAM user who may be a member of the newly created group.

## Response

Review the group's permissions. Identify which users were added to the group.
