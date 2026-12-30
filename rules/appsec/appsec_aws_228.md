# AWS Elasticsearch domain does not use an updated TLS policy misconfiguration detected in code

ID: appsec/appsec_aws_228
Severity: Low
Tags: cortex-cloud, appsec

The Transport Layer Security (TLS) protocol secures transmission of data between servers and web browsers, over the Internet, using standard encryption technology. To follow security best practices and the latest PCI compliance standards, enable the latest version of TLS protocol (i.e. TLS 1.2) for all your AWS Elasticsearch domains.

## Response

resource "aws_elasticsearch_domain" "pass" { domain_name = "pass" domain_endpoint_options { enforce_https = false tls_security_policy = "Policy-Min-TLS-1-2-2019-07" } cluster_config { instance_count = 2 } encrypt_at_rest { enabled = false } node_to_node_encryption { enabled = false } }
