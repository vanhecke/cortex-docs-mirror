# Bucket's object ownership controls were modified

ID: analytics/bucket-s-object-ownership-controls-were-modified
Severity: Low
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Data Detection & Response

S3 bucket object ownership controls were modified.

## Goal

Maintain control and access to data that resides inside the S3 bucket.

## Response

Check if {cloud_best_identity_match} intended to modify bucket's object ownership. Check if the {aws_s3bucket_identifier} bucket contains any sensitive information.
