# VNET Using External DNS Addresses misconfiguration detected in code

ID: appsec/appsec_azure_183
Severity: Medium
Tags: cortex-cloud, appsec

Ensure that VNET uses local DNS addresses

## Response

Resource: azurerm_virtual_network Arguments: dns_servers address_space resource "azurerm_virtual_network" "example" { name = "example-network" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name address_space = ["10.0.0.0/16"] # ... other configurations ... + dns_servers = ["10.0.0.5"] // Ensure DNS servers are within the VNET's address space }
