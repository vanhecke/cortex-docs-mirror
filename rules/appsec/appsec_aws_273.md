# Access is not controlled through Single Sign-On (SSO) misconfiguration detected in code
RuleID: APPSEC_AWS_273
Sev: LOW
Cat: IAM
Subcat: Authentication Policies
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-273

## Impact

This rule is designed to ensure that access to AWS resources is managed through Single Sign-On (SSO) instead of directly created AWS IAM users. Relying on IAM for user management can lead to various risks such as weak password policies or inadequate re-certification policies, which can potentially expose your AWS environment to security breaches. On the contrary, managing access through SSO allows for more consistent application of security policies across all users and reduces the chance of unauthorized access.

## How to Fix

Resource: aws_iam_user resource "aws_iam_user" "bad" { name = "example" path = "/system/" tags = { tag-key = "tag-value" } }
