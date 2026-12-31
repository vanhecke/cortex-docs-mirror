# Suspicious identity downloaded multiple objects from a bucket
Sev: Low
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Data from Cloud Storage (T1530); Automated Exfiltration (T1020)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/suspicious-identity-downloaded-multiple-objects-from-a-bucket

## Description

An identity downloaded multiple objects from a bucket, considerably more than usual. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment.

## Attacker's goals

Exfiltrate sensitive data from the cloud environment.

## Investigative actions

Check the accessed bucket and objects designation. Verify that the identity did not download any sensitive information that it shouldn't.

## Variations (fields that differ from the rule above)

### Suspicious identity with DevOps behavior downloaded multiple objects from a bucket
Sev: Informational

**Description:**
An identity with DevOps behavior downloaded multiple objects from a bucket, considerably more than usual. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment.

### Suspicious identity downloaded multiple objects from a bucket that contains sensitive files
Sev: Medium

**Description:**
An identity downloaded multiple objects from a bucket, considerably more than usual. This may indicate an attacker's attempt to download sensitive data from a bucket in the cloud environment. The bucket contains sensitive files.

### Suspicious identity downloaded multiple objects from a backup storage bucket
Sev: Medium
