# AWS Config must record all possible resources misconfiguration detected in code

ID: appsec/appsec2_aws_48
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies resources for which AWS Config recording is enabled but recording for all possible resources are disabled. AWS Config provides an inventory of your AWS resources and a history of configuration changes to these resources. You can use AWS Config to define rules that evaluate these configurations for compliance. Hence, it is important to enable this feature.

## Response

resource "aws_config_configuration_recorder" "pass_recorder" { name = "example" role_arn = aws_iam_role.r.arn recording_group { include_global_resource_types = true } } resource "aws_config_configuration_recorder_status" "pass" { name = aws_config_configuration_recorder.pass_recorder.name is_enabled = true }
