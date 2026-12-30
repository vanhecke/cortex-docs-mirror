# AWS S3 Object Versioning is disabled misconfiguration detected in code

ID: appsec/appsec_aws_21
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies the S3 buckets which have Object Versioning disabled. S3 Object Versioning is an important capability in protecting your data within a bucket. Once you enable Object Versioning, you cannot remove it; you can suspend Object Versioning at any time on a bucket if you do not wish for it to persist. It is recommended to enable Object Versioning on S3.

## Response

To fix this issue, ensure that the VersioningConfiguration property in the AWS::S3::Bucket resource is configured with Status set to Enabled. Example: Resources: MyS3Bucket: Type: AWS::S3::Bucket Properties: BucketName: example-bucket VersioningConfiguration: Status: Enabled ...
