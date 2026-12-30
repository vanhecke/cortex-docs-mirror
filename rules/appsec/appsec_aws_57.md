# AWS S3 Bucket has an ACL defined which allows public WRITE access misconfiguration detected in code

ID: appsec/appsec_aws_57
Severity: High
Tags: cortex-cloud, appsec

S3 Bucket has an ACL defined which allows public WRITE access.

## Response

Resource: AWS::S3::Bucket Arguments: Properties.AccessControl Type: AWS::S3::Bucket Properties: ... - AccessControl: PublicReadWrite
