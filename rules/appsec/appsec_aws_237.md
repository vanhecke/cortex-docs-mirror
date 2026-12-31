# Ensure AWS API gateway enables Create before Destroy misconfiguration detected in code
RuleID: APPSEC_AWS_237
Sev: LOW
Cat: Compute
Subcat: Unsanctioned Resource Or Type
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-aws-237

## Impact

It is recommended to enable create_before_destroy argument inside the resource lifecycle configuration block to avoid a possible outage when the API Gateway needs to be recreated during an update.

## How to Fix

resource "aws_api_gateway_rest_api" "example" { name = "example" + lifecycle { + create_before_destroy = true + } }
