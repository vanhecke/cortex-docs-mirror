# AWS SNS topic has SSE disabled misconfiguration detected in code
RuleID: APPSEC_AWS_26
Sev: MEDIUM
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-26

## Impact

Amazon SNS is a publishers and subscribers messaging service. When you publish messages to encrypted topics, customer master keys (CMK), powered by AWS KMS, can be used to encrypt your messages. If you operate in a regulated market, such as HIPAA for healthcare, PCI DSS for finance, or FedRAMP for government, you need to ensure sensitive data messages passed in this service are encrypted at rest.

## How to Fix

Type: AWS::SNS::Topic Properties: ... + KmsMasterKeyId: "kms_id"
