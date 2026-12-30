# Foreign account was granted permissions to S3 bucket via resource-based policy

ID: analytics/foreign-account-was-granted-permissions-to-s3-bucket-via-resource-based-policy
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response

Foreign account was granted access to S3 bucket.

## Goal

The attacker wants to maintain control over the resource.

## Response

Check if the {cloud_best_identity_match} intended to modify {aws_s3bucket_identifier} policy. Check the permissions that were granted to the {aws_grantee_project}. Restrict permissions for the {aws_grantee_project} if needed.

## Variation 1: Foreign account was granted permissions to S3 bucket via resource-based policy with suspicious indicators

Name: Foreign account was granted permissions to S3 bucket via resource-based policy with suspicious indicators
Severity: Low
