# Domain Name System Security Extensions (DNSSEC) signing is not enabled for Amazon Route 53 public ho

ID: appsec/appsec2_aws_38
Severity: High
Tags: cortex-cloud, appsec

This rule detects when Domain Name System Security Extensions (DNSSEC) signing is not enabled for Amazon Route 53 public hosted zones.

## Response

Resource: aws_route53_zone, aws_route53_hosted_zone_dnssec, aws_route53_key_signing_key, aws_route53_zone_association By including both the aws_route53_hosted_zone_dnssec and aws_route53_key_signing_key resources and not associating the zone with a VPC, this configuration will securely sign the hosted zone.
