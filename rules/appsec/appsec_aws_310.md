# CloudFront distributions do not have origin failover configured misconfiguration detected in code
RuleID: APPSEC_AWS_310
Sev: MEDIUM
Cat: Public Exposure
Subcat: Load Balancing
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-310

## Impact

This rule refers to the configuration of origin failover for CloudFront distributions in AWS. An origin failover setup guarantees that if one resource fails, another takes over to keep applications running. Not having an origin failover configuration in CloudFront can lead to service disruptions if the primary resource fails. The rule checks whether origin failover is properly configured and recommends setting it up if not, to ensure resources' high availability and reliability.

## How to Fix

Resource: aws_cloudfront_distribution Arguments: default_root_object To fix this issue, you need to set a default root object in your Cloudfront distribution. resource "aws_cloudfront_distribution" "s3_distribution" { .... default_root_object = "index.html" .... }
