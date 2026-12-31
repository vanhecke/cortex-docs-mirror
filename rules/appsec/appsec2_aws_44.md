# AWS route table with VPC peering overly permissive to all traffic misconfiguration detected in code
RuleID: APPSEC2_AWS_44
Sev: LOW
Cat: Public Exposure
Subcat: VPC VCN VNet
FW: Terraform
Prov: AWS
MappedRule: 307c7a74-7fed-4087-b0b0-2215d690267b
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec2-aws-44

## Impact

This rule identifies VPC route tables with VPC peering connection which are overly permissive to all traffic. Being highly selective in peering routing tables is a very effective way of minimizing the impact of breach as resources outside of these routes are inaccessible to the peered VPC.

## How to Fix

{ "resource "aws_route" "aws_route_pass_1" { route_table_id = "rtb-4fbb3ac4" destination_cidr_block = "10.0.1.0/22" vpc_peering_connection_id = "pcx-45ff3dc1" } ", }
