# AWS S3 bucket RestrictPublicBucket is not set to True misconfiguration detected in code

ID: appsec/appsec_aws_56
Severity: Medium
Tags: cortex-cloud, appsec

The S3 Block Public Access configuration enables specifying whether S3 should restrict public bucket policies for buckets in this account. Setting RestrictPublicBucket to TRUE restricts access to buckets with public policies to only AWS services and authorized users within this account. Enabling this setting does not affect previously stored bucket policies. Public and cross-account access within any public bucket policy, including non-public delegation to specific accounts, is blocked.

## Response

Resource: AWS::S3::Bucket Arguments: Properties.PublicAccessBlockConfiguration.RestrictPublicBuckets Type: 'AWS::S3::Bucket' Properties: ... PublicAccessBlockConfiguration: ... + RestrictPublicBuckets: true
