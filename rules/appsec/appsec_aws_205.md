# AWS AMI launch permissions are not limited misconfiguration detected in code
RuleID: APPSEC_AWS_205
Sev: LOW
Cat: IAM
Subcat: Overly Permissive
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-205

## Impact

It is recommended not to give the ability to launch AMIs across multiple accounts, and if it is implemented, make sure it is properly used.

## How to Fix

resource "aws_ami_launch_permission" "remove_equivalent_block" { - image_id = "ami-2345678" - account_id = "987654321" - }
