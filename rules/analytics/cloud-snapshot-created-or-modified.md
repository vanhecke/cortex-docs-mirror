# Cloud snapshot created or modified
Sev: Informational
Tactic: Exfiltration (TA0010); Collection (TA0009); Defense Impairment (TA0112)
Tech: Transfer Data to Cloud Account (T1537); Modify Cloud Compute Infrastructure (T1578); Data from Cloud Storage (T1530)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/cloud-snapshot-created-or-modified

## Description

A cloud identity has created or modified a cloud snapshot.

## Attacker's goals

Exfiltrate sensitive data that resides on the snapshot.

## Investigative actions

Check if the identity intended to create or modify the snapshot. Check if the identity performed additional malicious operations within the cloud environment.

## Variations (fields that differ from the rule above)

### Cloud snapshot was configured for public access
Sev: Low

### Cloud snapshot was shared with an unusual AWS account(s)
Sev: Low

**Investigative actions:**
Check if the identity intended to create or modify the snapshot. Check if the identity performed additional malicious operations within the cloud environment. Check which AWS accounts the snapshot was shared with.

### Previously unseen GCP principal was bound to cloud snapshot
Sev: Low

**Investigative actions:**
Check if the identity intended to create or modify the snapshot. Check if the identity performed additional malicious operations within the cloud environment. Restrict permissions from suspicious GCP Principal.
