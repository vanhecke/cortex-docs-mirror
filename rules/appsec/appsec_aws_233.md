# AWS ACM certificate does not enable Create before Destroy misconfiguration detected in code
RuleID: APPSEC_AWS_233
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-aws-233

## Impact

It is recommended to enable create_before_destroy argument inside the resource lifecycle configuration block to avoid a possible outage when the certificate needs to be recreated during an update.

## How to Fix

resource "aws_acm_certificate" "example" { domain_name = "example.com" validation_method = "DNS" + lifecycle { + create_before_destroy = true + } }
