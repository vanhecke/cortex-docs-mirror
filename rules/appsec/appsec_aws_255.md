# AWS DLM-cross region schedules are not encrypted misconfiguration detected in code
RuleID: APPSEC_AWS_255
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-255

## Impact

As a best practice enable encryption for your AWS DLM-cross region schedules to improve data security without making changes to your business or applications.

## How to Fix

resource "aws_cloudfront_response_headers_policy" "pass" { name = "test" security_headers_config { strict_transport_security { access_control_max_age_sec = 31536000 include_subdomains = true override = true preload = true } } }
