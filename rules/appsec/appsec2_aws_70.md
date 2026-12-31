# AWS API Gateway method lacking authorization or API keys misconfiguration detected in code
RuleID: APPSEC2_AWS_70
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec2-aws-70

## Impact

This rule detects whether an API Gateway method is missing authorization or an API key. It is crucial to implement these security measures to ensure that only authenticated and authorized users can access the API. Without such controls, APIs could be exposed to unauthorized access and potential misuse, leading to data breaches, unauthorized data modifications, and other security vulnerabilities. Proper authorization mechanisms and API keys help safeguard sensitive information and maintain the integrity of the API.

## How to Fix

Resource: aws_api_gateway_method, aws_api_gateway_rest_api Arguments: authorization, api_key_required In this example, the Terraform configuration defines an API Gateway method and configures it for secure access using AWS IAM authentication and an API key. resource "aws_api_gateway_method" "example" { ... # Ensure that authorization is set authorization = "AWS_IAM" # Optionally, you can also indicate that an API key is required api_key_required = true }
