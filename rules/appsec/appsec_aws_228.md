# AWS Elasticsearch domain does not use an updated TLS policy misconfiguration detected in code
RuleID: APPSEC_AWS_228
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-228

## Impact

The Transport Layer Security (TLS) protocol secures transmission of data between servers and web browsers, over the Internet, using standard encryption technology. To follow security best practices and the latest PCI compliance standards, enable the latest version of TLS protocol (i.e. TLS 1.2) for all your AWS Elasticsearch domains.

## How to Fix

resource "aws_elasticsearch_domain" "pass" { domain_name = "pass" domain_endpoint_options { enforce_https = false tls_security_policy = "Policy-Min-TLS-1-2-2019-07" } cluster_config { instance_count = 2 } encrypt_at_rest { enabled = false } node_to_node_encryption { enabled = false } }
