# Cloud snapshot created or modified

ID: analytics/cloud-snapshot-created-or-modified
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537), Modify Cloud Compute Infrastructure (T1578), Data from Cloud Storage (T1530)
Tactics: Exfiltration (TA0010), Collection (TA0009), Defense Impairment (TA0112)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Configuration, Data Detection & Response

A cloud identity has created or modified a cloud snapshot.

## Goal

Exfiltrate sensitive data that resides on the snapshot.

## Response

Check if the identity intended to create or modify the snapshot. Check if the identity performed additional malicious operations within the cloud environment.

## Variation 1: Cloud snapshot was configured for public access

Name: Cloud snapshot was configured for public access
Severity: Low

## Variation 2: Cloud snapshot was shared with an unusual AWS account(s)

Name: Cloud snapshot was shared with an unusual AWS account(s)
Severity: Low
Response: Check if the identity intended to create or modify the snapshot. Check if the identity performed additional malicious operations within the cloud environment. Check which AWS accounts the snapshot was shared with.

## Variation 3: Previously unseen GCP principal was bound to cloud snapshot

Name: Previously unseen GCP principal was bound to cloud snapshot
Severity: Low
Response: Check if the identity intended to create or modify the snapshot. Check if the identity performed additional malicious operations within the cloud environment. Restrict permissions from suspicious GCP Principal.
