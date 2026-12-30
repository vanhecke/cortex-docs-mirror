# Alibaba Cloud RAM password policy does not have a number misconfiguration detected in code

ID: appsec/appsec_ali_14
Severity: Medium
Tags: cortex-cloud, appsec

This rule identifies Alibaba Cloud accounts that do not have a number in the password policy. As a security best practice, configure a strong password policy for secure access to the Alibaba Cloud console.

## Response

Resource: alicloud_ram_account_password_policy Arguments: require_numbers To mitigate this issue, ensure the require_numbers attribute in the alicloud_ram_account_password_policy resource is set to true. Example: resource "alicloud_ram_account_password_policy" "example" { ... + require_numbers = true }
