# Azure HTTP (port 80) access from the internet is not restricted misconfiguration detected in code
RuleID: APPSEC_AZURE_160
Sev: LOW
Cat: Public Exposure
Subcat: Sensitive Ports
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-160

## Impact

Restricting access to Azure HTTP (port 80) from the internet can help improve the security of your resources. Port 80 is used for HTTP traffic, and allowing access to it from the internet can expose your resources to potential security threats, such as malware, data breaches, and unauthorized access.

## How to Fix

Resource: azurerm_network_security_rule Arguments: destination_port_range resource "azurerm_network_security_rule" "https" { name = "example" access = "Allow" direction = "Inbound" network_security_group_name = "azurerm_network_security_group.example.name" priority = 100 protocol = "Tcp" resource_group_name = "azurerm_resource_group.example.name" destination_port_range = 443 source_address_prefix = "Internet" }
