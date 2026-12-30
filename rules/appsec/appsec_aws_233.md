# AWS ACM certificate does not enable Create before Destroy misconfiguration detected in code

ID: appsec/appsec_aws_233
Severity: Low
Tags: cortex-cloud, appsec

It is recommended to enable create_before_destroy argument inside the resource lifecycle configuration block to avoid a possible outage when the certificate needs to be recreated during an update.

## Response

resource "aws_acm_certificate" "example" { domain_name = "example.com" validation_method = "DNS" + lifecycle { + create_before_destroy = true + } }
