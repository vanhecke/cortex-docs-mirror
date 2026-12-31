# AWS API Gateway Domain does not use a modern security policy misconfiguration detected in code
RuleID: APPSEC_AWS_206
Sev: LOW
Cat: Public Exposure
Subcat: APIs
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-206

## Impact

AWS API Gateway Domain allows you to set the security policy. Using TLS 1_0 allows you to use insecure cypher suites.

## How to Fix

resource "aws_api_gateway_domain_name" "example" { ... ... }
