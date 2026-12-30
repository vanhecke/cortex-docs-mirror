# Cloud snapshot of a database or storage instance was publicly shared

ID: analytics/cloud-snapshot-of-a-database-or-storage-instance-was-publicly-shared
Severity: Medium
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration, Cloud Data Asset Public Exposure, Data Detection & Response

A cloud identity has publicly shared a snapshot of a database or storage instance.

## Goal

Exfiltrate sensitive data that resides on the snapshot.

## Response

Check if the identity intended to share the snapshot publicly. Check if the identity performed additional malicious operations within the cloud environment.
