# AWS Lambda function is not configured for function-level concurrent execution Limit misconfiguration
RuleID: APPSEC_AWS_115
Sev: LOW
Cat: Compute
Subcat: Overprovisioned
FW: CloudFormation, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-aws-115

## Impact

Adding concurrency to Lambda initializes that number of execution environments for multiple parallel requests at low latency. However, this could spike costs and open the door for abuse. Adding concurrency limits can prevent a rapid spike in usage and costs, while also increasing or lowering the default concurrency limit.

## How to Fix

Resource: AWS::Lambda::Function, AWS::Serverless::Function Arguments: Properties/ReservedConcurrentExecutions Type: AWS::Lambda::Function Properties: ... ReservedConcurrentExecutions: 100 ...
