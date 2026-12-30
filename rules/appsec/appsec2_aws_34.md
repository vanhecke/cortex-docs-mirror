# AWS SSM Parameter is not encrypted misconfiguration detected in code

ID: appsec/appsec2_aws_34
Severity: Low
Tags: cortex-cloud, appsec

As a best practice enable encryption for your AWS SSM Parameter to improve data security without making changes to your business or applications.

## Response

resource "aws_ssm_parameter" "aws_ssm_parameter_ok" { name = "sample" * type = "SecureString" value = "test" description = "policy test" tier = "Standard" allowed_pattern = ".*" data_type = "text" }
