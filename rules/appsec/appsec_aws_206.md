# AWS API Gateway Domain does not use a modern security policy misconfiguration detected in code

ID: appsec/appsec_aws_206
Severity: Low
Tags: cortex-cloud, appsec

AWS API Gateway Domain allows you to set the security policy. Using TLS 1_0 allows you to use insecure cypher suites.

## Response

resource "aws_api_gateway_domain_name" "example" { ... ... }
