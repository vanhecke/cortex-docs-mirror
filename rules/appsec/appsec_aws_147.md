# CodeBuild projects are not encrypted misconfiguration detected in code
RuleID: APPSEC_AWS_147
Sev: MEDIUM
Cat: Storage
Subcat: Encryption
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-147

## Impact

Encrypting your CodeBuild projects helps protect your data from unauthorized access or tampering. That way, you can ensure that only authorized users can access and modify the contents of your projects. Such action can help protect against external threats such as hackers or malware, as well as internal threats such as accidental or unauthorized access.

## How to Fix

Resource: aws_codebuild_project Arguments: encryption_key resource "aws_codebuild_project" "example" { ... + encryption_key = "AWS_Key_Management_Service_example" }
