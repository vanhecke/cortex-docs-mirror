# A cloud snapshot of AWS database or storage was modified or shared

ID: analytics/a-cloud-snapshot-of-aws-database-or-storage-was-modified-or-shared
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Configuration, Data Detection & Response

A cloud identity has shared a snapshot of an AWS database or storage instance.

## Goal

Exfiltrate sensitive data that resides on the snapshot.

## Response

Check if the identity intended to modify the snapshot. Check if the identity performed additional malicious operations within the cloud environment.

## Variation 1: Cloud snapshot of a database or storage instance was shared public

Name: Cloud snapshot of a database or storage instance was shared public
Severity: Low
Response: Check if the identity intended to modify the snapshot. Check if the identity performed additional malicious operations within the cloud environment. Check if snapshot contained sensitive information and investigate aws account that shared it.

## Variation 2: Cloud snapshot of a database or storage instance was shared with an unknown AWS account

Name: Cloud snapshot of a database or storage instance was shared with an unknown AWS account
Severity: Low
Response: Check if the identity intended to modify the snapshot. Check if the identity performed additional malicious operations within the cloud environment. Check which AWS accounts the snapshot was shared with.
