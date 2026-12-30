# AWS IAM password policy does allow password reuse misconfiguration detected in code

ID: appsec/appsec_aws_13
Severity: High
Tags: cortex-cloud, appsec

Password policies are used to enforce the creation and use of password complexity. Your IAM password policy must prevent reuse of passwords. Each password should be brand new to increase security, especially from a brute force attack.

## Response

resource "aws_iam_account_password_policy" "strict" { ... + apassword_reuse_prevention = 24 }
