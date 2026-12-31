# IAM User has access to the console misconfiguration detected in code
RuleID: APPSEC2_AWS_22
Sev: MEDIUM
Cat: IAM
Subcat: Overly Permissive
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec2-aws-22

## Impact

It is generally a good security practice to ensure that IAM users do not have access to the AWS Management Console. This can help to reduce the risk of unauthorized access to your AWS resources and prevent potential data breaches. By denying console access to IAM users, you can ensure that only authorized administrators have access to the console.

## How to Fix

{ "resource "aws_iam_user" "pass" { name = "tech-user" } resource "aws_iam_user_login_profile" "fail" { user = aws_iam_user.fail.name } ##not connected with pgp_key value", }
