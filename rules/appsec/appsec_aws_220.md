# AWS Cloudsearch does not use HTTPs misconfiguration detected in code

ID: appsec/appsec_aws_220
Severity: Low
Tags: cortex-cloud, appsec

CloudSearch is a managed search service for your web service. CloudSearch Domains allow you to enforce that requests come over HTTPS, encrypting those requests.

## Response

Terraform resource "aws_cloudsearch_domain" "example" { ... ... }
