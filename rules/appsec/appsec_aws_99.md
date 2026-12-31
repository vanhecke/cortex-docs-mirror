# AWS Glue security configuration encryption is not enabled misconfiguration detected in code
RuleID: APPSEC_AWS_99
Sev: HIGH
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-99

## Impact

Ensure that AWS Glue has encryption enabled. AWS glue has three possible components that could be encrypted: Cloudwatch, job bookmarks and S3 buckets. This check ensures that each is set correctly.

## How to Fix

Resources: Resource0: Type: AWS::Glue::SecurityConfiguration Properties: ... EncryptionConfiguration: CloudWatchEncryption: + CloudWatchEncryptionMode: SSE-KMS #any value but 'DISABLED' ... JobBookmarksEncryption: + JobBookmarksEncryptionMode: CSE-KMS #any value but 'DISABLED' ... S3Encryptions: + S3EncryptionMode: SSE-KMS #any value but 'DISABLED' ...s
