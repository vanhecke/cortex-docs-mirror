# Workspace root volumes are not encrypted misconfiguration detected in code
RuleID: APPSEC_AWS_156
Sev: MEDIUM
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-156

## Impact

Encrypting your Workspace root volumes helps protect your data from unauthorized access or tampering. That way, you can ensure that only authorized users can access and modify the contents of your volumes. Such action can help protect against external threats such as hackers or malware, as well as internal threats such as accidental or unauthorized access.

## How to Fix

Resource: AWS::WorkSpaces::Workspace Arguments: Properties.RootVolumeEncryptionEnabled Type: AWS::WorkSpaces::Workspace ... Properties: ... + RootVolumeEncryptionEnabled: true
