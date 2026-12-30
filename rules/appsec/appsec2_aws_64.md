# A Policy is not Defined for KMS Key misconfiguration detected in code

ID: appsec/appsec2_aws_64
Severity: Medium
Tags: cortex-cloud, appsec

This rule is designed to detect situations where the KMS key policy is undefined within your AWS environment. KMS keys are essential for data encryption and it's crucial to monitor and manage the policies that define their use to ensure data security is maintained.

## Response

Resource: aws_kms_key Arguments: policy The policy argument should be specified to define the KMS key policy. Secure code example: The above code is secure because it defines a valid key policy for the KMS key, ensuring that access and usage are managed according to the organization's requirements. resource "aws_kms_key" "example" { description = "KMS key for example" policy = <<POLICY { "Version": "2012-10-17", "Id": "default", "Statement": [ { "Sid": "DefaultAllow", "Effect": "Allow", "Principal": { "AWS": "arn:aws:iam::123456789012:root" }, "Action": "kms:*", "Resource": "*" } ] } POLICY }
