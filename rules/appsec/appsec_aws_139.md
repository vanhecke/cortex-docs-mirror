# AWS RDS cluster delete protection is disabled misconfiguration detected in code

ID: appsec/appsec_aws_139
Severity: Low
Tags: cortex-cloud, appsec

Enabling deletion protection on Amazon Relational Database Service (RDS) clusters and instances can help to prevent accidental deletion. When deletion protection is enabled, you cannot delete the RDS cluster or instance using the AWS Management Console, the AWS CLI, or the RDS API. This can be helpful if you want to ensure that your RDS resources are not deleted accidentally, either by yourself or by someone else with access to your AWS account.

## Response

Resource: aws_rds_cluster Arguments: deletion_protection resource "aws_rds_cluster" "default" { ... + deletion_protection = true }
