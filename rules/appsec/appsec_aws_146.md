# AWS RDS DB snapshot is not encrypted misconfiguration detected in code
RuleID: APPSEC_AWS_146
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: c246e82d-85f0-4ead-b08b-4b7478ce6bcf
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-146

## Impact

Encrypting your RDS database cluster snapshots helps protect your data from unauthorized access or tampering. That way, you can ensure that only authorized users can access and modify the contents of your cluster snapshots. Such action can help protect against external threats such as hackers or malware, as well as internal threats such as accidental or unauthorized access.

## How to Fix

Resource: aws_db_cluster_snapshot Arguments: storage_encrypted resource "aws_db_cluster_snapshot" "example" { ... + storage_encrypted = true }
