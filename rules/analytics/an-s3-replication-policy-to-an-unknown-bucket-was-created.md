# An S3 replication policy to an unknown bucket was created

ID: analytics/an-s3-replication-policy-to-an-unknown-bucket-was-created
Severity: Low
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration, Cloud Data Asset Configuration, Data Detection & Response

An S3 replication policy was added to an S3 bucket. The referenced destination bucket was not seen in your tenant in the last 30 days.

## Goal

Exfiltrate data to an unknown bucket.

## Response

Check the legitimacy of the referenced destination bucket. Review further logs for the source bucket. Review further actions performed by the identity.

## Variation 1: Unusual S3 replication policy to an unknown bucket was created

Name: Unusual S3 replication policy to an unknown bucket was created
Description: An S3 replication policy was added to an S3 bucket. The referenced destination bucket was not seen in your tenant in the last 30 days. The operation was not performed in your organization in the last 30 days.

## Variation 2: An S3 replication policy to an unknown bucket was created by an admin identity

Name: An S3 replication policy to an unknown bucket was created by an admin identity
Severity: Informational
Description: An S3 replication policy was added to an S3 bucket. The referenced destination bucket was not seen in your tenant in the last 30 days. The identity has an administrative behavior.

## Variation 3: An S3 replication policy to an unknown bucket was created - denied attempt

Name: An S3 replication policy to an unknown bucket was created - denied attempt
Description: A denied attempt to create an S3 replication policy to an unknown bucket.
