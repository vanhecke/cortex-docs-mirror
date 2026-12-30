# Azure Key Vault Public Network Access Control misconfiguration detected in code

ID: appsec/appsec_azure_189
Severity: High
Tags: cortex-cloud, appsec

Ensure that Azure Key Vault disables public network access

## Response

Resource: azurerm_key_vault Arguments: public_network_access_enabled network_acls resource "azurerm_key_vault" "example" { name = "example-kv" resource_group_name = azurerm_resource_group.example.name location = azurerm_resource_group.example.location # ... other configurations ... + public_network_access_enabled = false network_acls { #... configurations... + ip_rules = ["<valid_ip_range>"] } }
