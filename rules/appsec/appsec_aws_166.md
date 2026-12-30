# Backup Vault is not encrypted at rest using KMS CMK misconfiguration detected in code

ID: appsec/appsec_aws_166
Severity: Medium
Tags: cortex-cloud, appsec

Encrypting your data and resources with KMS helps protect your data from unauthorized access or tampering. By encrypting your data, you can ensure that only authorized users can access and decrypt the data, and that the data is protected while in storage or in transit. Such action can help protect against external threats such as hackers or malware, as well as internal threats such as accidental or unauthorized access.

## Response

Resource: AWS::Backup::BackupVault Arguments: Properties.EncryptionKeyArn Type: AWS::Backup::BackupVault Properties: ... + EncryptionKeyArn: example.arn/aws_kms_key
