# Unencrypted RDS global clusters misconfiguration detected in code
RuleID: APPSEC_AWS_140
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-140

## Impact

Encrypting your RDS global clusters helps protect your data from unauthorized access or tampering. That way, you can ensure that only authorized users can access and modify the contents of your repositories. Such action can help protect against external threats such as hackers or malware, as well as internal threats such as accidental or unauthorized access.

## How to Fix

Resource: aws_rds_global_cluster Arguments: storage_encrypted resource "aws_rds_global_cluster" "example" { ... + storage_encrypted = true }
