# AWS AppSync has field-level logging disabled misconfiguration detected in code
RuleID: APPSEC_AWS_194
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: CloudFormation, Terraform
Prov: AWS
MappedRule: bffc2f87-93bd-44fe-b73a-be84220fa8eb
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-aws-194

## Impact

It is recommended to have a proper logging process for AWS AppSync in order to detect anomalous configuration activity. It is used to track configuration changes conducted manually and programmatically and trace back unapproved changes.

## How to Fix

resource "aws_appsync_graphql_api" "all" { authentication_type = "API_KEY" name = "example" log_config { cloudwatch_logs_role_arn = "aws_iam_role.example.arn" field_log_level = "ALL" } }
