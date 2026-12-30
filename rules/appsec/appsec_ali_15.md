# Alibaba Cloud RAM password policy does not have a symbol misconfiguration detected in code

ID: appsec/appsec_ali_15
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies Alibaba Cloud accounts that do not have a symbol in the password policy. As a security best practice, configure a strong password policy for secure access to the Alibaba Cloud console.

## Response

Resource: alicloud_ram_account_password_policy Arguments: require_symbols To mitigate this issue, ensure the require_symbols attribute in the alicloud_ram_account_password_policy resource is set to true. Example: resource "alicloud_ram_account_password_policy" "example" { ... + require_symbols = true }
