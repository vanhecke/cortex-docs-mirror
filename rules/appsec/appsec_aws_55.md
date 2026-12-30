# AWS S3 bucket IgnorePublicAcls is not set to True misconfiguration detected in code

ID: appsec/appsec_aws_55
Severity: Medium
Tags: cortex-cloud, appsec

The IgnorePublicAcls setting causes S3 to ignore all public ACLs on a bucket and any objects that it contains. Enabling this setting does not affect the persistence of any existing ACLs and does not prevent new public ACLs from being set. This setting will block public access granted by ACLs while still allowing PUT Object calls that include a public ACL.

## Response

Resource: AWS::S3::Bucket Arguments: Properties.PublicAccessBlockConfiguration.IgnorePublicAcls Type: 'AWS::S3::Bucket' Properties: ... PublicAccessBlockConfiguration: ... + IgnorePublicAcls: true
