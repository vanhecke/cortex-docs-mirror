# An AWS S3 bucket configuration was modified

ID: analytics/an-aws-s3-bucket-configuration-was-modified
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Data Encrypted for Impact (T1486)
Tactics: Impact (TA0040), Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Configuration, Data Detection & Response

An AWS S3 bucket configuration has been modified.

## Goal

Modify storage configuration to detection or allow access to sensitive information.

## Response

Examine AWS S3 access to identify any suspicious activity.* Check which S3 buckets were affected.
