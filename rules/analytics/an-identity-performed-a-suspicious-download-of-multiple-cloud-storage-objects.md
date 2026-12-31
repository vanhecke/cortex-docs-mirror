# An identity performed a suspicious download of multiple cloud storage objects
Sev: Informational
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Data from Cloud Storage (T1530); Automated Exfiltration (T1020)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-identity-performed-a-suspicious-download-of-multiple-cloud-storage-objects

## Description

An identity downloaded multiple objects from cloud storage. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment.

## Attacker's goals

Exfiltrate sensitive data from the cloud environment.

## Investigative actions

Check the accessed bucket and objects designation. Verify that the identity did not download any sensitive information that it shouldn't.

## Variations (fields that differ from the rule above)

### An identity performed a suspicious download of multiple cloud storage objects from an internal IP

### An identity performed a suspicious download of multiple cloud storage objects
Sev: High

**Description:**
An identity downloaded multiple objects from cloud storage. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment. This large volume of downloaded cloud storage objects had not been seen across all projects for the last 30 days.

### An identity performed a suspicious download of multiple cloud storage objects
Sev: Medium

**Description:**
An identity downloaded multiple objects from cloud storage. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment. This large volume of downloaded cloud storage objects had not been seen in this project for the last 30 days.

### An identity performed a suspicious download of multiple cloud storage objects from multiple buckets
Sev: Medium

**Description:**
An identity downloaded multiple objects from cloud storage. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment. This large volume of downloaded cloud storage objects from several buckets had not been seen for the last 30 days.
