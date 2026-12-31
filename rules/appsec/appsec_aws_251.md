# AWS CloudTrail logging is disabled misconfiguration detected in code
RuleID: APPSEC_AWS_251
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: Terraform
Prov: AWS
MappedRule: 674cfb15-a1cd-415b-b312-d41b3a096d83
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-aws-251

## Impact

It is recommended to have a proper logging process for AWS CloudTrail in order to track configuration changes conducted manually and programmatically and trace back unapproved changes.

## How to Fix

resource "aws_cloudtrail" "pass" { name = "TRAIL" s3_bucket_name = aws_s3_bucket.test.id include_global_service_events = true enable_logging = true kms_key_id = aws_kms_key.test.arn }
