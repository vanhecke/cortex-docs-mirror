# AWS AMI launch permissions are not limited misconfiguration detected in code

ID: appsec/appsec_aws_205
Severity: Low
Tags: cortex-cloud, appsec

It is recommended not to give the ability to launch AMIs across multiple accounts, and if it is implemented, make sure it is properly used.

## Response

resource "aws_ami_launch_permission" "remove_equivalent_block" { - image_id = "ami-2345678" - account_id = "987654321" - }
