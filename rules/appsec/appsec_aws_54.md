# AWS S3 Bucket BlockPublicPolicy is not set to True misconfiguration detected in code
RuleID: APPSEC_AWS_54
Sev: MEDIUM
Cat: Storage
Subcat: Permissions
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-54

## Impact

This rule ensures that Amazon S3 buckets have the block public policy setting enabled. Enabling this setting ensures that public bucket policies cannot be set, which helps prevent unauthorized access to the data stored in the S3 bucket. This rule checks whether the BlockPublicPolicy option is enabled in the PublicAccessBlockConfiguration of S3 buckets.

## How to Fix

To fix this issue, ensure that the BlockPublicPolicy property in the PublicAccessBlockConfiguration of the AWS::S3::Bucket resource is set to true. Example: Resources: MyS3Bucket: Type: AWS::S3::Bucket Properties: BucketName: example-bucket PublicAccessBlockConfiguration: + BlockPublicPolicy: true ...
