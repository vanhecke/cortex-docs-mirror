# AWS Elastic File System (EFS) is not encrypted using Customer Managed Key misconfiguration detected
RuleID: APPSEC_AWS_184
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-184

## Impact

This rule identifies Elastic File Systems (EFSs) which are encrypted with default KMS keys and not with Keys managed by Customer. It is a best practice to use customer managed KMS Keys to encrypt your EFS data. It gives you full control over the encrypted data.

## How to Fix

Resource: aws_efs_file_system Arguments: encrypted resource "aws_efs_file_system" "enabled" { creation_token = "example" kms_key_id = <kms key> }
