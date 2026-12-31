# Alibaba Cloud RAM password policy does not have a number misconfiguration detected in code
RuleID: APPSEC_ALI_14
Sev: MEDIUM
Cat: IAM
Subcat: Authentication Policies
FW: Terraform
Prov: ALIBABA_CLOUD
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-ali-14

## Impact

This rule identifies Alibaba Cloud accounts that do not have a number in the password policy. As a security best practice, configure a strong password policy for secure access to the Alibaba Cloud console.

## How to Fix

Resource: alicloud_ram_account_password_policy Arguments: require_numbers To mitigate this issue, ensure the require_numbers attribute in the alicloud_ram_account_password_policy resource is set to true. Example: resource "alicloud_ram_account_password_policy" "example" { ... + require_numbers = true }
