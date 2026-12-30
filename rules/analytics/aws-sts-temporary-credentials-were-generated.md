# AWS STS temporary credentials were generated

ID: analytics/aws-sts-temporary-credentials-were-generated
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Trusted Relationship (T1199), Forge Web Credentials (T1606)
Tactics: Persistence (TA0003), Initial Access (TA0001), Credential Access (TA0006)
Data sources: AWS Audit Log
Modules: Cloud

AWS STS temporary credentials were generated for an AWS identity.

## Goal

Gain access and persistence to AWS account.

## Response

Check which operation executed with the new credentials.
