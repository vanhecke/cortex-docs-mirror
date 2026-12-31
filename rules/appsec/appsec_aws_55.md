# AWS S3 bucket IgnorePublicAcls is not set to True misconfiguration detected in code
RuleID: APPSEC_AWS_55
Sev: MEDIUM
Cat: Storage
Subcat: Permissions
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-55

## Impact

The IgnorePublicAcls setting causes S3 to ignore all public ACLs on a bucket and any objects that it contains. Enabling this setting does not affect the persistence of any existing ACLs and does not prevent new public ACLs from being set. This setting will block public access granted by ACLs while still allowing PUT Object calls that include a public ACL.

## How to Fix

Resource: AWS::S3::Bucket Arguments: Properties.PublicAccessBlockConfiguration.IgnorePublicAcls Type: 'AWS::S3::Bucket' Properties: ... PublicAccessBlockConfiguration: ... + IgnorePublicAcls: true
