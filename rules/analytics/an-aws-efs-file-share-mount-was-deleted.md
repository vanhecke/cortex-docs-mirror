# An AWS EFS File-share mount was deleted
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-aws-efs-file-share-mount-was-deleted

## Description

An AWS EFS File-share mount was deleted.

## Attacker's goals

Modify or delete data stored in the EFS File-share.

## Investigative actions

Verify whether the identity that deleted the File-share should be making this action.
