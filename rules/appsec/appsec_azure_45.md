# Secrets are exposed in Azure VM customData misconfiguration detected in code

ID: appsec/appsec_azure_45
Severity: High
Tags: cortex-cloud, appsec

Ensure that no sensitive credentials are exposed in VM custom_data

## Response

Remove the following attribute from the Terraform resource. resource "azurerm_virtual_machine" "main" { name = "${var.prefix}-vm" ... os_profile { ... - custom_data = "MY_SECRET_VALUE" } ... }
