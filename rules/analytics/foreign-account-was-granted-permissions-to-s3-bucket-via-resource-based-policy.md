# Foreign account was granted permissions to S3 bucket via resource-based policy
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/foreign-account-was-granted-permissions-to-s3-bucket-via-resource-based-policy

## Description

Foreign account was granted access to S3 bucket.

## Attacker's goals

The attacker wants to maintain control over the resource.

## Investigative actions

Check if the {cloud_best_identity_match} intended to modify {aws_s3bucket_identifier} policy. Check the permissions that were granted to the {aws_grantee_project}. Restrict permissions for the {aws_grantee_project} if needed.

## Variations (fields that differ from the rule above)

### Foreign account was granted permissions to S3 bucket via resource-based policy with suspicious indicators
Sev: Low
