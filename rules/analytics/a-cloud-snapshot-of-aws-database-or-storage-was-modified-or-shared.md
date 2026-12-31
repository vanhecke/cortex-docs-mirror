# A cloud snapshot of AWS database or storage was modified or shared
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-cloud-snapshot-of-aws-database-or-storage-was-modified-or-shared

## Description

A cloud identity has shared a snapshot of an AWS database or storage instance.

## Attacker's goals

Exfiltrate sensitive data that resides on the snapshot.

## Investigative actions

Check if the identity intended to modify the snapshot. Check if the identity performed additional malicious operations within the cloud environment.

## Variations (fields that differ from the rule above)

### Cloud snapshot of a database or storage instance was shared public
Sev: Low

**Investigative actions:**
Check if the identity intended to modify the snapshot. Check if the identity performed additional malicious operations within the cloud environment. Check if snapshot contained sensitive information and investigate aws account that shared it.

### Cloud snapshot of a database or storage instance was shared with an unknown AWS account
Sev: Low

**Investigative actions:**
Check if the identity intended to modify the snapshot. Check if the identity performed additional malicious operations within the cloud environment. Check which AWS accounts the snapshot was shared with.
