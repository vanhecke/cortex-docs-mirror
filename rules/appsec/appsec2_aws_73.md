# AWS SQS queue encryption using default KMS key instead of CMK misconfiguration detected in code
RuleID: APPSEC2_AWS_73
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: 0a626f64-d911-4366-b7dc-629a6557d7b5
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec2-aws-73

## Impact

This rule detects whether AWS Simple Queue Service (SQS) queues are encrypted with default AWS-managed keys instead of customer-managed keys (CMKs). Using a customer-managed key (CMK) is recommended over default AWS-managed keys as CMKs provide enhanced security and greater control. With CMKs, users can define key policies, manage usage permissions, and monitor access controls and key rotations. By ensuring SQS queues use CMKs, organizations can enforce stricter access control and auditing, improving the security of data stored in and transmitted through SQS. In contrast, relying on AWS-managed keys shifts these controls to AWS, potentially broadening access and reducing user oversight.

## How to Fix

Resource: aws_sqs_queue Arguments: kms_master_key_id Specify the kms_master_key_id attribute in your aws_sqs_queue resource to ensure AWS SQS uses a Customer Managed Key (CMK) for AWS SQS encryption instead of the default AWS-managed keys. Provide the ARN of the CMK you intend to use for encryption in this attribute. This example shows how to modify an SQS queue resource in Terraform to use a CMK for encryption. resource "aws_sqs_queue" "example" { ... + kms_master_key_id = aws_kms_key.example.arn ... }
