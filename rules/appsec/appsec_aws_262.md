# AWS Kendra index Server side encryption does not use Customer Managed Keys (CMKs) misconfiguration d
RuleID: APPSEC_AWS_262
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/ai-and-machine-learning/appsec-aws-262

## Impact

This rule identifies Kendra index servers which are encrypted with default KMS keys and not with Keys managed by Customer. It is a best practice to use customer managed KMS Keys to encrypt your Kendra index server data. It gives you full control over the encrypted data.

## How to Fix

Resource: aws_kendra_index Arguments: server_side_encryption_configuration.kms_key_id resource "aws_kendra_index" "pass" { name = "example" role_arn = aws_iam_role.this.arn server_side_encryption_configuration { kms_key_id = data.aws_kms_key.this.arn } }
