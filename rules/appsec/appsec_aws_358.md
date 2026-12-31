# AWS GitHub Actions OIDC authorization policies allow for unsafe claims or claim order misconfigurati
RuleID: APPSEC_AWS_358
Sev: HIGH
Cat: IAM
Subcat: Overly Permissive
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-358

## Impact

This rule detects whether AWS IAM policies using GitHub Actions OIDC authorization are configured with potentially unsafe claims or claim orders. Misconfigured claims can lead to security vulnerabilities by allowing unauthorized access or unsafe token usage, potentially resulting in privilege escalation or abuse. Specifically, the rule checks for: Missing or invalid conditions on the sub variable. Wildcard values or generic claims that could be abused. Unsafe claim formats or orders in the sub variable.

## How to Fix

Resource: aws_iam_policy_document Argument: principals, condition To mitigate this issue, ensure the condition in the aws_iam_policy_document resource: Avoids wildcards (*) or unsafe claim structures Ensures claims follow safe and restricted formats. Abusable claims include: "workflow", "environment", "ref", "context", "head_ref", "base_ref" Uses a specific repository reference. Example: data "aws_iam_policy_document" "example" { version = "2012-10-17" statement { effect = "Allow" action = [ "sts:AssumeRoleWithWebIdentity" ] principals { identifiers = ["arn:aws:iam::123456123456:oidc-provider/token.actions.githubusercontent.com"] type = "Federated" } condition { test = "StringEquals" - values = ["*"] + values = ["repo:myOrg/myRepo:*"] variable = "token.actions.githubusercontent.com:sub" } } }
