# An AWS EFS File-share mount was deleted

ID: analytics/an-aws-efs-file-share-mount-was-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response

An AWS EFS File-share mount was deleted.

## Goal

Modify or delete data stored in the EFS File-share.

## Response

Verify whether the identity that deleted the File-share should be making this action.
