# AWS S3 Bucket BlockPublicPolicy is not set to True misconfiguration detected in code

ID: appsec/appsec_aws_54
Severity: Medium
Tags: cortex-cloud, appsec

This rule ensures that Amazon S3 buckets have the block public policy setting enabled. Enabling this setting ensures that public bucket policies cannot be set, which helps prevent unauthorized access to the data stored in the S3 bucket. This rule checks whether the BlockPublicPolicy option is enabled in the PublicAccessBlockConfiguration of S3 buckets.

## Response

To fix this issue, ensure that the BlockPublicPolicy property in the PublicAccessBlockConfiguration of the AWS::S3::Bucket resource is set to true. Example: Resources: MyS3Bucket: Type: AWS::S3::Bucket Properties: BucketName: example-bucket PublicAccessBlockConfiguration: + BlockPublicPolicy: true ...
