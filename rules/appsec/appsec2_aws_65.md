# AWS S3 bucket access control lists (ACLs) in use misconfiguration detected in code
RuleID: APPSEC2_AWS_65
Sev: LOW
Cat: Public Exposure
Subcat: Storage Buckets
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: b8e3f191-9cfb-4707-8a82-cb5f784f7694
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec2-aws-65

## Impact

Amazon S3 Access Control Lists (ACLs) allow users to specify granular permissions on S3 objects. While they provide flexible permission options, they can also be a source of misconfigurations that could lead to unintended data exposure. Enabling the bucket ownership controls with the BucketOwnerEnforced rule ensures that only the bucket owner has access to the S3 objects, thus effectively disabling any public ACL permissions. Ensuring that ACLs for S3 buckets are disabled reduces the risk of unintended data exposure, especially when there are multiple AWS accounts.

## How to Fix

Resource: aws_s3_bucket_ownership_controls Arguments: rule.object_ownership resource "aws_s3_bucket_ownership_controls" "example" { bucket = aws_s3_bucket.example.bucket rule { + object_ownership = "BucketOwnerEnforced" } }
