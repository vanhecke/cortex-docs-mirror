# AWS resources that support tags do not have Tags misconfiguration detected in code
RuleID: APPSEC_AWS_CUSTOM_1
Sev: LOW
Cat: Monitoring
Subcat: Tags and metadata
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-aws-custom-1

## Impact

Many AWS resources support tags. Without tags, it is difficult to organize, manage and track resources. Tags allow you to add metadata to a resource to help identify ownership, perform cost / billing analysis, and to enrich a resource with other valuable information, such as descriptions and environment names. While there are many ways that tags can be used, we recommend you follow a tagging practice. View AWS's recommended tagging best practices here.

## How to Fix

The example below shows how to tag a security group in Terraform. The syntax is generally the same for any taggable resource type. resource "aws_security_group" "sg" { name = "my-sg" ... + tags = { + Environment = "dev" + Owner = "apps-team" + } }
