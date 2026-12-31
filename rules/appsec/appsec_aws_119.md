# AWS DynamoDB encrypted using AWS owned CMK instead of AWS managed CMK misconfiguration detected in c
RuleID: APPSEC_AWS_119
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 458c6ad0-ed21-4a99-872a-431ef81deb05
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-119

## Impact

This rule detects whether DynamoDB tables are encrypted at rest and, if so, whether they are using a Customer Managed Key (CMK) for encryption, which provides an added layer of security, rather than the default AWS-owned keys. Encrypting DynamoDB tables with AWS KMS Customer Managed Keys (CMKs) enhances data security by giving you control over the encryption keys. This control enables detailed key management, including key rotation, key policies, and audit capabilities through CloudTrail. Therefore, ensuring DynamoDB tables are encrypted with KMS Customer Managed CMKs is crucial for sensitive data requiring stringent compliance and security standards.

## How to Fix

CloudFormation To mitigate this issue, ensure the SSESpecification attribute specifies SSEEnabled as true and includes a KMSMasterKeyId pointing to a Customer Managed CMK. Resources: SecureDynamoDBTable: Type: 'AWS::DynamoDB::Table' Properties: ... SSESpecification: SSEEnabled: true + KMSMasterKeyId: 'alias/YourKMSCMKAlias' # Specify your KMS Customer Managed CMK ARN or Alias
