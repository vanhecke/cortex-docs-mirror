# AWS IAM Role's Trusted Policy Modification Allows Cross-Account Access

ID: analytics/aws-iam-role-s-trusted-policy-modification-allows-cross-account-access
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003), Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity has updated an IAM role's trust policy to allow external AWS account access.

## Goal

Obtaining persistency by assuming a role in the target's environment.

## Response

Investigate any unusual activity originating from the suspected identity. Investigate any unusual activity performed in the assumed role sessions when originating from the allowed added accounts. Validate the legitimacy of the AWS accounts that were allowed external access.
