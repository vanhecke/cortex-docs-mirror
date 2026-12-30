# AWS IAM resource group deletion

ID: analytics/aws-iam-resource-group-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud

An AWS IAM resource group was deleted, this action may affect the permissions of the members of the deleted group.

## Goal

An attacker may interrupt the availability of an account, this may revoke access to the account.

## Response

Check what members were affected by this action.
