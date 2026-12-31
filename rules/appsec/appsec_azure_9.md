# Azure RDP Internet access is not restricted misconfiguration detected in code
RuleID: APPSEC_AZURE_9
Sev: HIGH
Cat: Public Exposure
Subcat: Sensitive Ports
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-azure-9

## Impact

Ensure that RDP access is restricted from the internet

## How to Fix

Resource: azurerm_network_security_rule Arguments: access + protocol + destination_port_range + source_address_prefix resource "azurerm_network_security_rule" "example" { ... - access = "Allow" - protocol = "TCP" - destination_port_range = ["3389" / <port range including 3389>]] - source_address_prefix = "*" / "0.0.0.0" / "<nw>/0" / "/0" / "internet" / "any" ... }
