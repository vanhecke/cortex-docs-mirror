# Bucket's block public access setting disabled or deleted

ID: analytics/bucket-s-block-public-access-setting-disabled-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Data Detection & Response

S3 bucket block public access setting turned off or deleted.

## Goal

Expose bucket to the public and maintain access to bucket's resources avoiding detection.

## Response

Check if {cloud_best_identity_match} intended to modify block public access settings. Check if the {bucket_name} bucket contains any sensitive information.
