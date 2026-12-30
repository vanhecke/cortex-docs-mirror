# AWS Lambda function is not configured for function-level concurrent execution Limit misconfiguration

ID: appsec/appsec_aws_115
Severity: Low
Tags: cortex-cloud, appsec

Adding concurrency to Lambda initializes that number of execution environments for multiple parallel requests at low latency. However, this could spike costs and open the door for abuse. Adding concurrency limits can prevent a rapid spike in usage and costs, while also increasing or lowering the default concurrency limit.

## Response

Resource: AWS::Lambda::Function, AWS::Serverless::Function Arguments: Properties/ReservedConcurrentExecutions Type: AWS::Lambda::Function Properties: ... ReservedConcurrentExecutions: 100 ...
