# Azure RDP Internet access is not restricted misconfiguration detected in code

ID: appsec/appsec_azure_9
Severity: High
Tags: cortex-cloud, appsec

Ensure that RDP access is restricted from the internet

## Response

Resource: azurerm_network_security_rule Arguments: access + protocol + destination_port_range + source_address_prefix resource "azurerm_network_security_rule" "example" { ... - access = "Allow" - protocol = "TCP" - destination_port_range = ["3389" / <port range including 3389>]] - source_address_prefix = "*" / "0.0.0.0" / "<nw>/0" / "/0" / "internet" / "any" ... }
