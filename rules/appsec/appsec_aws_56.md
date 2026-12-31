# AWS S3 bucket RestrictPublicBucket is not set to True misconfiguration detected in code
RuleID: APPSEC_AWS_56
Sev: MEDIUM
Cat: Storage
Subcat: Permissions
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-56

## Impact

The S3 Block Public Access configuration enables specifying whether S3 should restrict public bucket policies for buckets in this account. Setting RestrictPublicBucket to TRUE restricts access to buckets with public policies to only AWS services and authorized users within this account. Enabling this setting does not affect previously stored bucket policies. Public and cross-account access within any public bucket policy, including non-public delegation to specific accounts, is blocked.

## How to Fix

Resource: AWS::S3::Bucket Arguments: Properties.PublicAccessBlockConfiguration.RestrictPublicBuckets Type: 'AWS::S3::Bucket' Properties: ... PublicAccessBlockConfiguration: ... + RestrictPublicBuckets: true
