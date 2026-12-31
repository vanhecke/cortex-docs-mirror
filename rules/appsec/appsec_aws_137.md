# AWS Elasticsearch is not configured inside a VPC misconfiguration detected in code
RuleID: APPSEC_AWS_137
Sev: LOW
Cat: Public Exposure
Subcat: VPC VCN VNet
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-137

## Impact

AWS Elasticsearch domains that reside within a VPC have an extra layer of security when compared to ES domains that use public endpoints. Launching an Amazon ES cluster within an AWS VPC enables secure communication between the ES cluster (domain) and other AWS services without the need for an Internet Gateway, a NAT device or a VPN connection and all traffic remains secure within the AWS Cloud.

## How to Fix

Resource: aws_elasticsearch_domain Arguments: vpc_options resource "aws_elasticsearch_domain" "es" { domain_name = var.domain elasticsearch_version = "6.3" cluster_config { instance_type = "m4.large.elasticsearch" } + vpc_options { + subnet_ids = [ + data.aws_subnet_ids.selected.ids[0], + data.aws_subnet_ids.selected.ids[1], + ] security_group_ids = [aws_security_group.es.id] } }
