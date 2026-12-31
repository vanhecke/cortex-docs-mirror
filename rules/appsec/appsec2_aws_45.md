# AWS Config Recording is disabled misconfiguration detected in code
RuleID: APPSEC2_AWS_45
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: Terraform
Prov: AWS
MappedRule: 58d5da42-26f2-466b-8642-c2301d1bf510
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec2-aws-45

## Impact

AWS Config is a web service that performs configuration management of supported AWS resources within your account and delivers log files to you. AWS config uses configuration recorder to detect changes in your resource configurations and capture these changes as configuration items. It continuously monitors and records your AWS resource configurations and allows you to automate the evaluation of recorded configurations against desired configurations. This rule generates alerts when AWS Config recorder is not enabled.

## How to Fix

resource "aws_config_configuration_recorder" "pass_recorder" { name = "example" role_arn = aws_iam_role.r.arn recording_group { include_global_resource_types = true } } resource "aws_config_configuration_recorder_status" "pass" { name = aws_config_configuration_recorder.pass_recorder.name is_enabled = true }
