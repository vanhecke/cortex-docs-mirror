# An RDS snapshot was exported to an unknown bucket

ID: analytics/an-rds-snapshot-was-exported-to-an-unknown-bucket
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Data Detection & Response, Cloud Data Asset Exfiltration

An RDS snapshot was exported to an unknown S3 bucket. The destination bucket has not been seen in your tenant in the last 30 days.

## Goal

Exfiltrate data to an unknown bucket.

## Response

Check the legitimacy of the destination bucket. Review further logs for the source RDS instance. Review further actions performed by the identity.

## Variation 1: Failed RDS snapshot export attempt to an unknown bucket

Name: Failed RDS snapshot export attempt to an unknown bucket
Description: A failed attempt to export an RDS snapshot to an unknown bucket.
