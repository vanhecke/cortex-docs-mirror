# AWS IAM password policy does allow password reuse misconfiguration detected in code
RuleID: APPSEC_AWS_13
Sev: HIGH
Cat: IAM
Subcat: Authentication Policies
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-13

## Impact

Password policies are used to enforce the creation and use of password complexity. Your IAM password policy must prevent reuse of passwords. Each password should be brand new to increase security, especially from a brute force attack.

## How to Fix

resource "aws_iam_account_password_policy" "strict" { ... + apassword_reuse_prevention = 24 }
