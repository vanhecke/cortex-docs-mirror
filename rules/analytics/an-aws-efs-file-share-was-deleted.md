# An AWS EFS file-share was deleted

ID: analytics/an-aws-efs-file-share-was-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response

An AWS EFS File-share has been deleted.

## Goal

Gain access to sensitive data stored on the AWS EFS File-share.

## Response

Check the AWS EFS File-shares for any modifications or deletions.
