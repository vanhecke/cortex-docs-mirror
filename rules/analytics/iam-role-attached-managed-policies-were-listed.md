# IAM role-attached managed policies were listed

ID: analytics/iam-role-attached-managed-policies-were-listed
Severity: Informational
Type: analytics_bioc
MITRE: Account Discovery: Cloud Account (T1087.004)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log
Modules: Cloud

AWS IAM managed policies that are attached to a role were listed.

## Goal

Identify users and roles in a cloud environment to find privileged accounts for further exploitation.

## Response

Determine which managed policies were listed.* Investigate any suspicious activities related to the identity and the role.
