# AWS Elastic File System (EFS) is not encrypted using Customer Managed Key misconfiguration detected

ID: appsec/appsec_aws_184
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies Elastic File Systems (EFSs) which are encrypted with default KMS keys and not with Keys managed by Customer. It is a best practice to use customer managed KMS Keys to encrypt your EFS data. It gives you full control over the encrypted data.

## Response

Resource: aws_efs_file_system Arguments: encrypted resource "aws_efs_file_system" "enabled" { creation_token = "example" kms_key_id = <kms key> }
