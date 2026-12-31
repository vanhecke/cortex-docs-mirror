# AWS VPC subnets should not allow automatic public IP assignment misconfiguration detected in code
RuleID: APPSEC_AWS_130
Sev: LOW
Cat: Public Exposure
Subcat: VPC VCN VNet
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: 11743cd3-35e4-4639-91e1-bc87b52d4cf5
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-130

## Impact

VPC subnet is a part of the VPC having its own rules for traffic. Assigning the Public IP to the subnet automatically (on launch) can accidentally expose the instances within this subnet to internet and should be edited to 'No' post creation of the Subnet.

## How to Fix

Resource: aws_subnet Arguments: map_public_ip_on_launch resource "aws_subnet" "test" { ... + map_public_ip_on_launch = false }
