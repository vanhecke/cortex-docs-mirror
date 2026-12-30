# AWS copied AMIs are not encrypted misconfiguration detected in code

ID: appsec/appsec_aws_235
Severity: Low
Tags: cortex-cloud, appsec

As a best practice enable encryption for your AWS copied AMIs to improve data security without making changes to your business or applications.

## Response

resource "aws_ami_copy" "pass" { name = "terraform-example" description = "A copy of ami-xxxxxxxx" source_ami_id = "ami-xxxxxxxx" source_ami_region = "us-west-1" encrypted = true tags = { Name = "HelloWorld" test = "failed" } }
