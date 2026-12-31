# AWS S3 Bucket has an ACL defined which allows public WRITE access misconfiguration detected in code
RuleID: APPSEC_AWS_57
Sev: HIGH
Cat: Storage
Subcat: Permissions
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-57

## Impact

S3 Bucket has an ACL defined which allows public WRITE access.

## How to Fix

Resource: AWS::S3::Bucket Arguments: Properties.AccessControl Type: AWS::S3::Bucket Properties: ... - AccessControl: PublicReadWrite
