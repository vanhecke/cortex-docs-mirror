# AWS Customer Master Key (CMK) rotation is not enabled misconfiguration detected in code
RuleID: APPSEC_AWS_7
Sev: LOW
Cat: IAM
Subcat: Expired Key Controls
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 497f7e2c-b702-47c7-9a07-f0f6404ac896
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-7

## Impact

This policy identifies Customer Master Keys (CMKs) that are not enabled with key rotation. AWS KMS (Key Management Service) allows customers to create master keys to encrypt sensitive data in different services. As a security best practice, it is important to rotate the keys periodically so that if the keys are compromised, the data in the underlying service is still secure with the new keys.

## How to Fix

Resource: AWS::KMS::Key Attribute: EnableKeyRotation - (Optional) Specifies whether key rotation is enabled. Defaults to false. Type: AWS::KMS::Key Properties: ... + EnableKeyRotation: true0
