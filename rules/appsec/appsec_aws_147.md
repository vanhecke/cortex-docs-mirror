# CodeBuild projects are not encrypted misconfiguration detected in code

ID: appsec/appsec_aws_147
Severity: Medium
Tags: cortex-cloud, appsec

Encrypting your CodeBuild projects helps protect your data from unauthorized access or tampering. That way, you can ensure that only authorized users can access and modify the contents of your projects. Such action can help protect against external threats such as hackers or malware, as well as internal threats such as accidental or unauthorized access.

## Response

Resource: aws_codebuild_project Arguments: encryption_key resource "aws_codebuild_project" "example" { ... + encryption_key = "AWS_Key_Management_Service_example" }
