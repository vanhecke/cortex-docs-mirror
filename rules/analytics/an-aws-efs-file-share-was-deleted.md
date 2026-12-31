# An AWS EFS file-share was deleted
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-aws-efs-file-share-was-deleted

## Description

An AWS EFS File-share has been deleted.

## Attacker's goals

Gain access to sensitive data stored on the AWS EFS File-share.

## Investigative actions

Check the AWS EFS File-shares for any modifications or deletions.
