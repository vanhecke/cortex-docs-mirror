# An AWS database service master user password was changed

ID: analytics/an-aws-database-service-master-user-password-was-changed
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Stealth Tactics, Cloud Data Asset Configuration, Data Detection & Response

An AWS database service master user password was changed.

## Goal

Gain access and control of the database.

## Response

Confirm the identity intended to perform this action. Follow further actions done by the identity. Check what other changes were made to the AWS Database instance or cluster.

## Variation 1: An AWS Database Service master user password was changed from an unusual country

Name: An AWS Database Service master user password was changed from an unusual country
Severity: Low

## Variation 2: An AWS Database Service master user password was changed by a non-DevOps identity

Name: An AWS Database Service master user password was changed by a non-DevOps identity
Severity: Low
