# AWS IAM password policy does not have an uppercase character misconfiguration detected in code

ID: appsec/appsec_aws_15
Severity: Low
Tags: cortex-cloud, appsec

Password policies are used to enforce the creation and use of password complexity. Your IAM password policy should be set for passwords to require the inclusion of different character types. The password policy should enforce passwords contain at least one uppercase letter, this increases security, especially from a brute force attack.

## Response

Terraform Resource: Argument: require_uppercase_characters 📌 NOTE\ All commands starting with aws iam update-account-password-policy can be combined into a single command.
