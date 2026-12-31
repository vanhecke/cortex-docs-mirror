# Azure Key Vault Public Network Access Control misconfiguration detected in code
RuleID: APPSEC_AZURE_189
Sev: HIGH
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-189

## Impact

Ensure that Azure Key Vault disables public network access

## How to Fix

Resource: azurerm_key_vault Arguments: public_network_access_enabled network_acls resource "azurerm_key_vault" "example" { name = "example-kv" resource_group_name = azurerm_resource_group.example.name location = azurerm_resource_group.example.location # ... other configurations ... + public_network_access_enabled = false network_acls { #... configurations... + ip_rules = ["<valid_ip_range>"] } }
