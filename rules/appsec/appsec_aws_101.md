# Neptune logging is not enabled misconfiguration detected in code
RuleID: APPSEC_AWS_101
Sev: HIGH
Cat: Logging
Subcat: Disabled or missing
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-aws-101

## Impact

This rule ensures that logging is enabled for Amazon Neptune clusters. Enabling logging for your Neptune clusters is critical for auditing and monitoring purposes. It helps in capturing database activities that can be useful for debugging and compliance requirements. This check validates that enable_cloudwatch_logs_exports includes the required log types.

## How to Fix

Resource: aws_neptune_cluster Arguments: enable_cloudwatch_logs_exports resource "aws_neptune_cluster" "Pike" { cluster_identifier = var.DBClusterIdentifier ... + enable_cloudwatch_logs_exports = ["audit"] } ---
