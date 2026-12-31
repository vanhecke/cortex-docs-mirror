# Default VPC is planned to be provisioned misconfiguration detected in code
RuleID: APPSEC_AWS_148
Sev: LOW
Cat: Public Exposure
Subcat: VPC VCN VNet
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-aws-148

## Impact

A default VPC is a VPC that is created for your AWS account when you create an AWS account. It includes a default security group and a default network access control list (NACL). Default VPCs have some limitations that might not be suitable for all use cases. Therefore, if you have specific requirements for your VPC, such as custom IP address ranges, support for PrivateLink or Transit Gateway, or the ability to delete the VPC, it might be more appropriate to create a custom VPC instead of using the default VPC.

## How to Fix

It is recommended for this resource to not be configured resource "aws_default_vpc" "default" { tags = { Name = "Default VPC" } }
