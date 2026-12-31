# AWS IAM password policy does not expire in 90 days misconfiguration detected in code
RuleID: APPSEC_AWS_9
Sev: LOW
Cat: IAM
Subcat: Authentication Policies
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: f53107a2-00b2-46fb-98a9-1f12262c7d44
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-9

## Impact

Password policies are used to enforce the creation and use of password complexity. Your IAM password policy should require passwords to be rotated or expired within a specified timeframe, we recommend passwords expire after 90 days or less. Reducing the lifetime of a password by enforcing regular password changes increases account resilience towards: Brute force attack. Passwords being stolen or compromised, sometimes without your knowledge. Web filters and proxy servers intercepting and recording traffic, including encrypted data. Use of the same user password across work, email, and personal systems. End user workstations compromised by a keystroke logger.

## How to Fix

resource "aws_iam_account_password_policy" "strict" { ... + max_password_age = 89 # greater than 0, less than 90 }
