# An RDS snapshot was exported to an unknown S3 bucket

ID: analytics/an-rds-snapshot-was-exported-to-an-unknown-s3-bucket
Severity: Low
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Data Detection & Response

An RDS snapshot was exported to an S3 bucket. The destination S3 bucket was not seen in your organization in the last 30 days.

## Goal

Exfiltrate data to an unknown bucket.

## Response

Check the legitimacy of the referenced destination bucket. Review further logs for the source snapshot ID. Review further actions performed by the identity and role.

## Variation 1: An RDS snapshot was exported to an unknown S3 bucket by an admin identity

Name: An RDS snapshot was exported to an unknown S3 bucket by an admin identity
Severity: Informational
Description: An RDS snapshot was exported to an S3 bucket. The destination S3 bucket was not seen in your organization in the last 30 days. The identity has an administrative behavior.

## Variation 2: An RDS snapshot was exported to an unknown S3 bucket with suspicious indicators

Name: An RDS snapshot was exported to an unknown S3 bucket with suspicious indicators
Severity: Medium

## Variation 3: An RDS snapshot was exported to an unknown S3 bucket - denied attempt

Name: An RDS snapshot was exported to an unknown S3 bucket - denied attempt
Severity: Informational
Description: A denied attempt to export an RDS snapshot to an unknown S3 bucket.
