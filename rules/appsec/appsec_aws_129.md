# Respective logs of Amazon RDS are disabled misconfiguration detected in code
RuleID: APPSEC_AWS_129
Sev: LOW
Cat: IAM
Subcat: Unused
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-129

## Impact

It is generally a good security practice to ensure that the respective logs of your Amazon RDS instances are enabled, as this can help you to monitor and track activity on your RDS instances. Logging can provide valuable information about the activity on your RDS instances, including details about connections, queries, and other types of events.

## How to Fix

Resource: aws_db_instance Arguments: enabled_cloudwatch_logs_exports resource "aws_db_instance" "mysql" { allocated_storage = 5 ... + enabled_cloudwatch_logs_exports = ["general", "error", "slowquery"] }
