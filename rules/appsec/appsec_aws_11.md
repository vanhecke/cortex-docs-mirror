# AWS IAM password policy does not have a lowercase character misconfiguration detected in code

ID: appsec/appsec_aws_11
Severity: Low
Tags: cortex-cloud, appsec

Password policies are used to enforce the creation and use of password complexity. Your IAM password policy should be set for passwords to require the inclusion of different character types. The password policy should enforce passwords contain at least one lowercase letter, this increases security, especially from a brute force attack.

## Response

resource "aws_iam_account_password_policy" "strict" { ... + require_lowercase_characters = true }
