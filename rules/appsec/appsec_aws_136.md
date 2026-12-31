# Unencrypted ECR repositories misconfiguration detected in code
RuleID: APPSEC_AWS_136
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-136

## Impact

Encrypting your ECR repositories helps protect your data from unauthorized access or tampering. That way, you can ensure that only authorized users can access and modify the contents of your repositories. Such action can help protect against external threats such as hackers or malware, as well as internal threats such as accidental or unauthorized access.

## How to Fix

Resource: AWS::ECR::Repository Arguments: Properties.EncryptionConfiguration.EncryptionType Resources: KMSEncryption: Type: AWS::ECR::Repository Properties: ... + EncryptionConfiguration: + EncryptionType: "KMS" ...
