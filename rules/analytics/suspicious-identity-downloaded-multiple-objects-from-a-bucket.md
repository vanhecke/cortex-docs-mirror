# Suspicious identity downloaded multiple objects from a bucket

ID: analytics/suspicious-identity-downloaded-multiple-objects-from-a-bucket
Severity: Low
Type: analytics
MITRE: Data from Cloud Storage (T1530), Automated Exfiltration (T1020)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response

An identity downloaded multiple objects from a bucket, considerably more than usual. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment.

## Goal

Exfiltrate sensitive data from the cloud environment.

## Response

Check the accessed bucket and objects designation. Verify that the identity did not download any sensitive information that it shouldn't.

## Variation 1: Suspicious identity with DevOps behavior downloaded multiple objects from a bucket

Name: Suspicious identity with DevOps behavior downloaded multiple objects from a bucket
Severity: Informational
Description: An identity with DevOps behavior downloaded multiple objects from a bucket, considerably more than usual. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment.

## Variation 2: Suspicious identity downloaded multiple objects from a bucket that contains sensitive files

Name: Suspicious identity downloaded multiple objects from a bucket that contains sensitive files
Severity: Medium
Description: An identity downloaded multiple objects from a bucket, considerably more than usual. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment. The bucket contains sensitive files.

## Variation 3: Suspicious identity downloaded multiple objects from a backup storage bucket

Name: Suspicious identity downloaded multiple objects from a backup storage bucket
Severity: Medium
