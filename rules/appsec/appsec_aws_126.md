# AWS EC2 instance detailed monitoring disabled misconfiguration detected in code
RuleID: APPSEC_AWS_126
Sev: MEDIUM
Cat: Monitoring
Subcat: Performance Monitoring
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-aws-126

## Impact

Enabling detailed monitoring for Amazon Elastic Compute Cloud (EC2) instances can provide you with additional data and insights about the performance and utilization of your instances. : Detailed monitoring can provide you with more data about the utilization of your instances, which can be helpful for capacity planning and optimization.

## How to Fix

Resource: aws_instance Arguments: monitoring resource "aws_instance" "test" { + monitoring = true }
