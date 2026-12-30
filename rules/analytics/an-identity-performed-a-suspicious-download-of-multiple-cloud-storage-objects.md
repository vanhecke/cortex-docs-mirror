# An identity performed a suspicious download of multiple cloud storage objects

ID: analytics/an-identity-performed-a-suspicious-download-of-multiple-cloud-storage-objects
Severity: Informational
Type: analytics
MITRE: Data from Cloud Storage (T1530), Automated Exfiltration (T1020)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response

An identity downloaded multiple objects from cloud storage. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment.

## Goal

Exfiltrate sensitive data from the cloud environment.

## Response

Check the accessed bucket and objects designation. Verify that the identity did not download any sensitive information that it shouldn't.

## Variation 1: An identity performed a suspicious download of multiple cloud storage objects from an internal IP

Name: An identity performed a suspicious download of multiple cloud storage objects from an internal IP

## Variation 2: An identity performed a suspicious download of multiple cloud storage objects

Severity: High
Description: An identity downloaded multiple objects from cloud storage. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment. This large volume of downloaded cloud storage objects had not been seen across all projects for the last 30 days.

## Variation 3: An identity performed a suspicious download of multiple cloud storage objects

Severity: Medium
Description: An identity downloaded multiple objects from cloud storage. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment. This large volume of downloaded cloud storage objects had not been seen in this project for the last 30 days.

## Variation 4: An identity performed a suspicious download of multiple cloud storage objects from multiple buckets

Name: An identity performed a suspicious download of multiple cloud storage objects from multiple buckets
Severity: Medium
Description: An identity downloaded multiple objects from cloud storage. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment. This large volume of downloaded cloud storage objects from several buckets had not been seen for the last 30 days.
