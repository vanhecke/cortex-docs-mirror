# Domain Name System Security Extensions (DNSSEC) signing is not enabled for Amazon Route 53 public ho
RuleID: APPSEC2_AWS_38
Sev: HIGH
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec2-aws-38

## Impact

This rule detects when Domain Name System Security Extensions (DNSSEC) signing is not enabled for Amazon Route 53 public hosted zones.

## How to Fix

Resource: aws_route53_zone, aws_route53_hosted_zone_dnssec, aws_route53_key_signing_key, aws_route53_zone_association By including both the aws_route53_hosted_zone_dnssec and aws_route53_key_signing_key resources and not associating the zone with a VPC, this configuration will securely sign the hosted zone.

## Define a Route 53 public hosted zone

resource "aws_route53_zone" "example" { name = "example.com" } # Enable DNSSEC for the hosted zone resource "aws_route53_hosted_zone_dnssec" "example" { hosted_zone_id = aws_route53_zone.example.zone_id } # Optionally, define a key signing key (KSK) for DNSSEC resource "aws_route53_key_signing_key" "example" { hosted_zone_id = aws_route53_zone.example.zone_id name = "example-key" key_management_service_arn = "arn:aws:kms:us-west-2:123456789012:key/your-kms-key-id" # Replace with your KMS key ARN status = "ACTIVE" }
