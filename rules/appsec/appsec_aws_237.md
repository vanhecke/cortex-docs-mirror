# Ensure AWS API gateway enables Create before Destroy misconfiguration detected in code

ID: appsec/appsec_aws_237
Severity: Low
Tags: cortex-cloud, appsec

It is recommended to enable create_before_destroy argument inside the resource lifecycle configuration block to avoid a possible outage when the API Gateway needs to be recreated during an update.

## Response

resource "aws_api_gateway_rest_api" "example" { name = "example" + lifecycle { + create_before_destroy = true + } }
