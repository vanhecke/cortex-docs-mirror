# AWS copied AMIs are not encrypted misconfiguration detected in code
RuleID: APPSEC_AWS_235
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-235

## Impact

As a best practice enable encryption for your AWS copied AMIs to improve data security without making changes to your business or applications.

## How to Fix

resource "aws_ami_copy" "pass" { name = "terraform-example" description = "A copy of ami-xxxxxxxx" source_ami_id = "ami-xxxxxxxx" source_ami_region = "us-west-1" encrypted = true tags = { Name = "HelloWorld" test = "failed" } }
