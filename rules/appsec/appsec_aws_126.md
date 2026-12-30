# AWS EC2 instance detailed monitoring disabled misconfiguration detected in code

ID: appsec/appsec_aws_126
Severity: Medium
Tags: cortex-cloud, appsec

Enabling detailed monitoring for Amazon Elastic Compute Cloud (EC2) instances can provide you with additional data and insights about the performance and utilization of your instances. : Detailed monitoring can provide you with more data about the utilization of your instances, which can be helpful for capacity planning and optimization.

## Response

Resource: aws_instance Arguments: monitoring resource "aws_instance" "test" { + monitoring = true }
