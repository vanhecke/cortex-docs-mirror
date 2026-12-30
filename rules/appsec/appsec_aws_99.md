# AWS Glue security configuration encryption is not enabled misconfiguration detected in code

ID: appsec/appsec_aws_99
Severity: High
Tags: cortex-cloud, appsec

Ensure that AWS Glue has encryption enabled. AWS glue has three possible components that could be encrypted: Cloudwatch, job bookmarks and S3 buckets. This check ensures that each is set correctly.

## Response

Resources: Resource0: Type: AWS::Glue::SecurityConfiguration Properties: ... EncryptionConfiguration: CloudWatchEncryption: + CloudWatchEncryptionMode: SSE-KMS #any value but 'DISABLED' ... JobBookmarksEncryption: + JobBookmarksEncryptionMode: CSE-KMS #any value but 'DISABLED' ... S3Encryptions: + S3EncryptionMode: SSE-KMS #any value but 'DISABLED' ...s
