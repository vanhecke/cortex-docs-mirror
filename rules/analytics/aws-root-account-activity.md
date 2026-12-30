# AWS root account activity

ID: analytics/aws-root-account-activity
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: AWS Audit Log
Modules: Cloud

The AWS root account has successfully performed an operation in the project.

## Goal

Use legitimate credentials of a cloud account to access resources.

## Response

Look for any signs the Root user is compromised. Determine if the Root credentials need to be changed.
