# AWS Code Artifact Domain is not encrypted by KMS using a Customer Managed Key (CMK) misconfiguration
RuleID: APPSEC_AWS_221
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-221

## Impact

This rule identifies Code Artifact Domains which are encrypted with default KMS keys and not with Keys managed by Customer. It is a best practice to use customer managed KMS Keys to encrypt your Code Artifact Domain data. It gives you full control over the encrypted data.

## How to Fix

resource "aws_codeartifact_domain" "pass" { domain = "example" encryption_key = aws_kms_key.example.arn tags = { "key" = "value" } }
