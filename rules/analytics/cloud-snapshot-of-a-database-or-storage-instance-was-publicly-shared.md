# Cloud snapshot of a database or storage instance was publicly shared
Sev: Medium
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration, Cloud Data Asset Public Exposure, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-snapshot-of-a-database-or-storage-instance-was-publicly-shared

## Description

A cloud identity has publicly shared a snapshot of a database or storage instance.

## Attacker's goals

Exfiltrate sensitive data that resides on the snapshot.

## Investigative actions

Check if the identity intended to share the snapshot publicly. Check if the identity performed additional malicious operations within the cloud environment.
