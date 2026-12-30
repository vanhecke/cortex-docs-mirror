# An unknown account was invited to the AWS organization

ID: analytics/an-unknown-account-was-invited-to-the-aws-organization
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

An unknown account was invited to your AWS organization. The target account was not seen in your tenant for the last 30 days.

## Goal

Establish persistent access to the compromised cloud account.

## Response

Identify the invited account ID and ownership. Review additional actions performed by the identity and role.
