# AWS SSM Parameter is not encrypted misconfiguration detected in code
RuleID: APPSEC2_AWS_34
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: Terraform
Prov: AWS
MappedRule: 22fc52a7-6446-4cf4-b5ac-c1631c52922d
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec2-aws-34

## Impact

As a best practice enable encryption for your AWS SSM Parameter to improve data security without making changes to your business or applications.

## How to Fix

resource "aws_ssm_parameter" "aws_ssm_parameter_ok" { name = "sample" * type = "SecureString" value = "test" description = "policy test" tier = "Standard" allowed_pattern = ".*" data_type = "text" }
