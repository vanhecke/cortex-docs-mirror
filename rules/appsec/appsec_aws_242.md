# AWS MWAA environment has scheduler logs disabled misconfiguration detected in code

ID: appsec/appsec_aws_242
Severity: Low
Tags: cortex-cloud, appsec

It is recommended to have a proper logging process for AWS MWAA environment scheduler in order to track configuration changes conducted manually and programmatically and trace back unapproved changes.

## Response

resource "aws_mwaa_environment" "pass" { dag_s3_path = "dags/" execution_role_arn = "aws_iam_role.example.arn" logging_configuration { dag_processing_logs { enabled = true log_level = "DEBUG" } scheduler_logs { enabled = true log_level = "INFO" } } name = "example" network_configuration { security_group_ids = ["aws_security_group.example.id"] subnet_ids = "aws_subnet.private[*].id" } source_bucket_arn = "aws_s3_bucket.example.arn" }
