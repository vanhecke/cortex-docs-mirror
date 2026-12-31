# Elasticsearch domains are not configured with a minimum of three dedicated master nodes misconfigura
RuleID: APPSEC_AWS_318
Sev: MEDIUM
Cat: Compute
Subcat: Unsanctioned Resource Or Type
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-aws-318

## Impact

This rule is ensuring that Elasticsearch domains are configured with at least three dedicated master nodes for high availability. Not having high availability for Elasticsearch domains could lead to unexpected outages and potential data loss. In addition, it provides resilience against system failures and ensures uninterrupted system operations. Therefore, ignoring this rule can cause significant harm to your database infrastructure and compromises the reliability of your services.

## How to Fix

Resource: aws_elasticsearch_domain, aws_opensearch_domain Arguments: cluster_config.dedicated_master_count Configure your Elasticsearch domain with at least three dedicated master nodes. This can be achieved by setting the 'dedicated_master_count' value to 3, under 'cluster_config'. Here is how your Terraform code should look: resource "aws_elasticsearch_domain" "example" { domain_name = "example" elasticsearch_version = "6.8" cluster_config { instance_type = "m4.large.elasticsearch" instance_count = "3" dedicated_master_enabled = true dedicated_master_count = '3' dedicated_master_type = "m4.large.elasticsearch" } }
