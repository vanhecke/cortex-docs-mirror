# AWS Elastic Load Balancer (Classic) with access log disabled misconfiguration detected in code
RuleID: APPSEC_AWS_92
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: a9ba38da-42c3-414c-911b-57ecbe2d9600
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-aws-92

## Impact

These access logs can be used to analyze traffic patterns and troubleshoot security and operational issues. Access logging is an optional feature of ELB that is disabled by default.

## How to Fix

Resource: AWS::ElasticLoadBalancing::LoadBalancer Arguments: Properties.AccessLoggingPolicy.Enabled Resources: Resource0: Type: 'AWS::ElasticLoadBalancing::LoadBalancer' Properties: ... AccessLoggingPolicy: ... + Enabled: true
