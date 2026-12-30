# AWS DynamoDB encrypted using AWS owned CMK instead of AWS managed CMK misconfiguration detected in c

ID: appsec/appsec_aws_119
Severity: Low
Tags: cortex-cloud, appsec

This rule detects whether DynamoDB tables are encrypted at rest and, if so, whether they are using a Customer Managed Key (CMK) for encryption, which provides an added layer of security, rather than the default AWS-owned keys. Encrypting DynamoDB tables with AWS KMS Customer Managed Keys (CMKs) enhances data security by giving you control over the encryption keys. This control enables detailed key management, including key rotation, key policies, and audit capabilities through CloudTrail. Therefore, ensuring DynamoDB tables are encrypted with KMS Customer Managed CMKs is crucial for sensitive data requiring stringent compliance and security standards.

## Response

CloudFormation To mitigate this issue, ensure the SSESpecification attribute specifies SSEEnabled as true and includes a KMSMasterKeyId pointing to a Customer Managed CMK. Resources: SecureDynamoDBTable: Type: 'AWS::DynamoDB::Table' Properties: ... SSESpecification: SSEEnabled: true + KMSMasterKeyId: 'alias/YourKMSCMKAlias' # Specify your KMS Customer Managed CMK ARN or Alias
