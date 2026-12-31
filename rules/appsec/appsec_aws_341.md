# AWS Auto Scaling group launch configuration configured with Instance Metadata Service hop count grea
RuleID: APPSEC_AWS_341
Sev: MEDIUM
Cat: Compute
Subcat: Unsanctioned Resource Or Type
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: d9b2ff26-a1b3-49a7-885a-dade1183d193
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-aws-341

## Impact

This rule checks if the Launch template in AWS (Amazon Web Services) has a metadata response hop limit greater than 1. The metadata response hop limit is a security setting that determines how many networking hops (steps) an EC2 instance metadata request can traverse. If this limit is set to a value greater than 1, it could allow an attacker to potentially intercept the request and gain access to sensitive information. So it's always safer to limit it to 1 to minimize vulnerabilities.

## How to Fix

Resource: aws_launch_configuration, aws_launch_template Arguments: metadata_options.http_put_response_hop_limit To fix the issue, you should enable the HttpPutResponseHopLimit on the AWS launch template and set it to 1. This limits the number of hops a metadata packet can take to 1, ensuring that the IMDSv1 is not reachable. resource "aws_launch_template" "default" { name = "example" block_device_mappings { device_name = "/dev/sda1" } instance_market_options { market_type = "spot" } metadata_options { http_tokens = "required" http_put_response_hop_limit = 1 } }
