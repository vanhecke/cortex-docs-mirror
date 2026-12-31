# Azure Network Security Group allows all traffic on SSH port 22 misconfiguration detected in code
RuleID: APPSEC_AZURE_10
Sev: LOW
Cat: Public Exposure
Subcat: Sensitive Ports
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 3beed53c-3f2d-47b6-bb6f-95da39ff0f26
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-10

## Impact

A potential security problem using SSH over the Internet is that attackers can use various brute force techniques to gain access to Azure Virtual Machines. Once the attackers gain access, they can use a virtual machine as a launch point for compromising other machines on the Azure Virtual Network. The attackers could also access and attack networked devices outside of Azure. We recommend you disable SSH access over the internet to Network Security Groups.

## How to Fix

Resource: azurerm_network_security_rule Arguments: access + protocol + destination_port_range + source_address_prefix resource "azurerm_network_security_rule" "example" { - access = "Allow" - protocol = "TCP" - destination_port_range = ["22" / <port range including 22>]] - source_address_prefix = "*" / "0.0.0.0" / "<nw>/0" / "/0" / "internet" / "any" }
