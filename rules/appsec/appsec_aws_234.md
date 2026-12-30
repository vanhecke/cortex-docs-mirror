# AWS ACM certificates does not have logging preference misconfiguration detected in code

ID: appsec/appsec_aws_234
Severity: Low
Tags: cortex-cloud, appsec

To guard against SSL/TLS certificates that are issued by mistake or by a compromised CA, some browsers like Chrome require that public certificates issued for a domain be recorded in a certificate transparency log. The domain name is recorded, but not the private key. Certificates that are not logged typically generate an error in the browser.

## Response

resource "aws_acm_certificate" "example" { domain_name = "example.com" validation_method = "DNS" + options { + certificate_transparency_logging_preference = "ENABLED" + } }
