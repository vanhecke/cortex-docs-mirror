# AWS IAM Role Created with Cross-Account Access

ID: analytics/aws-iam-role-created-with-cross-account-access
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003), Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity has created a new IAM role with trust policy that allows external AWS account access.

## Goal

Obtaining persistency by assuming a role in the target's environment.

## Response

Investigate any unusual activity originating from the suspected identity. Investigate any unusual activity performed in the assumed role sessions when originating from the allowed added accounts. Validate the legitimacy of the AWS accounts that were allowed external access.

## Variation 1: AWS IAM Role Created with Cross-Account Access using CloudFormation

Name: AWS IAM Role Created with Cross-Account Access using CloudFormation
Severity: Informational
