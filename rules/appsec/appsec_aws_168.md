# SQS queue policy is public and access is not restricted to specific services or principals misconfig
RuleID: APPSEC_AWS_168
Sev: HIGH
Cat: IAM
Subcat: Overly Permissive
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-168

## Impact

It is generally a best practice to restrict access to Amazon Simple Queue Service (SQS) queues to only the specific services or principals that require access. This can help to reduce the risk of unauthorized access to the data stored in your queues and protect against potential data breaches.

## How to Fix

Resource: aws_sqs_queue_policy Arguments: Statement resource "aws_sqs_queue_policy" "test" { ... policy = <<POLICY { "Version":"2012-10-17", "Statement":[ { "Principal": "*", + "Effect": "Deny", "Action": "sqs:SendMessage", "Resource": "${aws_sqs_queue_policy.q.arn}" } ] } POLICY }
