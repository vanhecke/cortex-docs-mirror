# An S3 replication policy to an unknown bucket was created
Sev: Low
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration, Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-s3-replication-policy-to-an-unknown-bucket-was-created

## Description

An S3 replication policy was added to an S3 bucket. The referenced destination bucket was not seen in your tenant in the last 30 days.

## Attacker's goals

Exfiltrate data to an unknown bucket.

## Investigative actions

Check the legitimacy of the referenced destination bucket. Review further logs for the source bucket. Review further actions performed by the identity.

## Variations (fields that differ from the rule above)

### Unusual S3 replication policy to an unknown bucket was created

**Description:**
An S3 replication policy was added to an S3 bucket. The referenced destination bucket was not seen in your tenant in the last 30 days. The operation was not performed in your organization in the last 30 days.

### An S3 replication policy to an unknown bucket was created by an admin identity
Sev: Informational

**Description:**
An S3 replication policy was added to an S3 bucket. The referenced destination bucket was not seen in your tenant in the last 30 days. The identity has an administrative behavior.

### An S3 replication policy to an unknown bucket was created - denied attempt

**Description:**
A denied attempt to create an S3 replication policy to an unknown bucket.
