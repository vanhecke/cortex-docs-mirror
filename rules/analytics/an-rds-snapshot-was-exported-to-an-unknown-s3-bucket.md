# An RDS snapshot was exported to an unknown S3 bucket
Sev: Low
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-rds-snapshot-was-exported-to-an-unknown-s3-bucket

## Description

An RDS snapshot was exported to an S3 bucket. The destination S3 bucket was not seen in your organization in the last 30 days.

## Attacker's goals

Exfiltrate data to an unknown bucket.

## Investigative actions

Check the legitimacy of the referenced destination bucket. Review further logs for the source snapshot ID. Review further actions performed by the identity and role.

## Variations (fields that differ from the rule above)

### An RDS snapshot was exported to an unknown S3 bucket by an admin identity
Sev: Informational

**Description:**
An RDS snapshot was exported to an S3 bucket. The destination S3 bucket was not seen in your organization in the last 30 days. The identity has an administrative behavior.

### An RDS snapshot was exported to an unknown S3 bucket with suspicious indicators
Sev: Medium

### An RDS snapshot was exported to an unknown S3 bucket - denied attempt
Sev: Informational

**Description:**
A denied attempt to export an RDS snapshot to an unknown S3 bucket.
