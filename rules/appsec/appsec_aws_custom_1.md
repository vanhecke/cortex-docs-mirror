# AWS resources that support tags do not have Tags misconfiguration detected in code

ID: appsec/appsec_aws_custom_1
Severity: Low
Tags: cortex-cloud, appsec

Many AWS resources support tags. Without tags, it is difficult to organize, manage and track resources. Tags allow you to add metadata to a resource to help identify ownership, perform cost / billing analysis, and to enrich a resource with other valuable information, such as descriptions and environment names. While there are many ways that tags can be used, we recommend you follow a tagging practice. View AWS's recommended tagging best practices here.

## Response

The example below shows how to tag a security group in Terraform. The syntax is generally the same for any taggable resource type. resource "aws_security_group" "sg" { name = "my-sg" ... + tags = { + Environment = "dev" + Owner = "apps-team" + } }
