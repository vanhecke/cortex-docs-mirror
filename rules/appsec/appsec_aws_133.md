# AWS RDS instance without Automatic Backup setting misconfiguration detected in code

ID: appsec/appsec_aws_133
Severity: Low
Tags: cortex-cloud, appsec

This check examines the attribute backup_retention_period this should have a value 1-35, and checks if its set to 0 which would disable the backup. This check is currently under review and maybe suppressed in future releases.

## Response

Resource: aws_rds_cluster Arguments: backup_retention_period resource "aws_rds_cluster" "test" { ... + backup_retention_period = 35 }
