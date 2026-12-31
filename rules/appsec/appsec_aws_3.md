# AWS EBS volumes are not encrypted misconfiguration detected in code
RuleID: APPSEC_AWS_3
Sev: HIGH
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-3

## Impact

Encrypting EBS volumes ensures that replicated copies of your images are secure even if they are accidentally exposed. AWS EBS encryption uses AWS KMS customer master keys (CMK) when creating encrypted volumes and snapshots. Storing EBS volumes in their encrypted state reduces the risk of data exposure or data loss. We recommend you encrypt all data stored in the EBS.

## How to Fix

{ "Resources: NewVolume: Type: AWS::EC2::Volume Properties: ... + Encrypted: true", }
