# Backup Vault is not encrypted at rest using KMS CMK misconfiguration detected in code
RuleID: APPSEC_AWS_166
Sev: MEDIUM
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-166

## Impact

Encrypting your data and resources with KMS helps protect your data from unauthorized access or tampering. By encrypting your data, you can ensure that only authorized users can access and decrypt the data, and that the data is protected while in storage or in transit. Such action can help protect against external threats such as hackers or malware, as well as internal threats such as accidental or unauthorized access.

## How to Fix

Resource: AWS::Backup::BackupVault Arguments: Properties.EncryptionKeyArn Type: AWS::Backup::BackupVault Properties: ... + EncryptionKeyArn: example.arn/aws_kms_key
