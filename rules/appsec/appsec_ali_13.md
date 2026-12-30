# Alibaba Cloud RAM password policy does not have a minimum of 14 characters misconfiguration detected

ID: appsec/appsec_ali_13
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies Alibaba Cloud accounts that do not have a minimum of 14 characters in the password policy. As a security best practice, configure a strong password policy for secure access to the Alibaba Cloud console.

## Response

Resource: alicloud_ram_account_password_policy Arguments: minimum_password_length To mitigate this issue, ensure the minimum_password_length attribute in the alicloud_ram_account_password_policy resource is set to 14 or higher. Example: resource "alicloud_ram_account_password_policy" "example" { ... + minimum_password_length = 15 }
