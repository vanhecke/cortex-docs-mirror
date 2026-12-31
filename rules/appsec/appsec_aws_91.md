# AWS Elastic Load Balancer v2 (ELBv2) with access log disabled misconfiguration detected in code
RuleID: APPSEC_AWS_91
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: b9cdd43b-3483-48a1-9a98-313c40d3989f
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-aws-91

## Impact

ELBv2 provide access logs that capture information about the TLS requests sent to NLBs. These access logs can be used to analyze traffic patterns and troubleshoot security and operational issues. Access logging is an optional feature of ELB that is disabled by default. There is no additional charge for access logs. You are charged storage costs for Amazon S3, but not charged for the bandwidth. After you enable access logging for your load balancer, ELBv2 captures the logs as compressed files and stores them in the Amazon S3 bucket that you specify.

## How to Fix

*Resource: AWS::ElasticLoadBalancingV2::LoadBalancer *Argument: Properties.LoadBalancerAttributes Resources: Resource0: Type: 'AWS::ElasticLoadBalancingV2::LoadBalancer' Properties: ... LoadBalancerAttributes: + - Key: access_logs.s3.enabled + Value: "true"
