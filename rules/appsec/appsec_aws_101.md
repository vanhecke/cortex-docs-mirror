# Neptune logging is not enabled misconfiguration detected in code

ID: appsec/appsec_aws_101
Severity: High
Tags: cortex-cloud, appsec

This rule ensures that logging is enabled for Amazon Neptune clusters. Enabling logging for your Neptune clusters is critical for auditing and monitoring purposes. It helps in capturing database activities that can be useful for debugging and compliance requirements. This check validates that enable_cloudwatch_logs_exports includes the required log types.

## Response

Resource: aws_neptune_cluster Arguments: enable_cloudwatch_logs_exports resource "aws_neptune_cluster" "Pike" { cluster_identifier = var.DBClusterIdentifier ... + enable_cloudwatch_logs_exports = ["audit"] } ---
