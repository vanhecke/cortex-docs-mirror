# AWS API deployments do not enable Create before Destroy misconfiguration detected in code

ID: appsec/appsec_aws_217
Severity: Low
Tags: cortex-cloud, appsec

It is recommended to enable create_before_destroy argument inside the resource lifecycle configuration block to avoid possible return errors such as BadRequestException: Active stages pointing to this deployment must be moved or deleted on recreation.

## Response

resource "aws_api_gateway_deployment" "example" { rest_api_id = aws_api_gateway_rest_api.example.id stage_name = "example" + lifecycle { + create_before_destroy = true + } }
