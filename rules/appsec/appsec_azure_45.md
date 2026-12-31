# Secrets are exposed in Azure VM customData misconfiguration detected in code
RuleID: APPSEC_AZURE_45
Sev: HIGH
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-azure-45

## Impact

Ensure that no sensitive credentials are exposed in VM custom_data

## How to Fix

Remove the following attribute from the Terraform resource. resource "azurerm_virtual_machine" "main" { name = "${var.prefix}-vm" ... os_profile { ... - custom_data = "MY_SECRET_VALUE" } ... }
