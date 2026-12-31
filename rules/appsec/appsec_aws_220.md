# AWS Cloudsearch does not use HTTPs misconfiguration detected in code
RuleID: APPSEC_AWS_220
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-220

## Impact

CloudSearch is a managed search service for your web service. CloudSearch Domains allow you to enforce that requests come over HTTPS, encrypting those requests.

## How to Fix

Terraform resource "aws_cloudsearch_domain" "example" { ... ... }
