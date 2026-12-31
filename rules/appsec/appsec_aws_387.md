# AWS SQS queue access policy is overly permissive misconfiguration detected in code
RuleID: APPSEC_AWS_387
Sev: LOW
Cat: Compute
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: 909d9fdc-8a80-4757-afbe-d1829939c40c
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-aws-387

## Impact

This rule identifies Simple Queue Service (SQS) queues that have an overly permissive access policy. It is highly recommended to have the least privileged access policy to protect the SQS queue from data leakage and unauthorized access. For more details: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-basic-examples-of-sqs-policies.html

## How to Fix

Ensure that the SQS queue policy does not allow public access by avoiding the use of wildcards (e.g., "*") in the policy without conditions. resource "aws_sqs_queue" "example" { ... policy = jsonencode({ Version = "2012-10-17" Statement = [ { Effect = "Allow" Action = "SQS:SendMessage" Resource = aws_sqs_queue.example.arn - Principal = "*" + Principal = { + AWS = "arn:aws:iam::123456789012:role/MyRole" + } } ] }) ... }
