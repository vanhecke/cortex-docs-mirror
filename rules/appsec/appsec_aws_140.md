# Unencrypted RDS global clusters misconfiguration detected in code

ID: appsec/appsec_aws_140
Severity: Low
Tags: cortex-cloud, appsec

Encrypting your RDS global clusters helps protect your data from unauthorized access or tampering. That way, you can ensure that only authorized users can access and modify the contents of your repositories. Such action can help protect against external threats such as hackers or malware, as well as internal threats such as accidental or unauthorized access.

## Response

Resource: aws_rds_global_cluster Arguments: storage_encrypted resource "aws_rds_global_cluster" "example" { ... + storage_encrypted = true }
