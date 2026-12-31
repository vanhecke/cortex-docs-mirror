# AWS RDS instance without Automatic Backup setting misconfiguration detected in code
RuleID: APPSEC_AWS_133
Sev: LOW
Cat: Storage
Subcat: Backups
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: 9f3a429b-53f7-4d54-b6a1-dd434d0599dd
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-133

## Impact

This check examines the attribute backup_retention_period this should have a value 1-35, and checks if its set to 0 which would disable the backup. This check is currently under review and maybe suppressed in future releases.

## How to Fix

Resource: aws_rds_cluster Arguments: backup_retention_period resource "aws_rds_cluster" "test" { ... + backup_retention_period = 35 }
