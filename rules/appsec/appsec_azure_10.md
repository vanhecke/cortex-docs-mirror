# Azure Network Security Group allows all traffic on SSH port 22 misconfiguration detected in code

ID: appsec/appsec_azure_10
Severity: Low
Tags: cortex-cloud, appsec

A potential security problem using SSH over the Internet is that attackers can use various brute force techniques to gain access to Azure Virtual Machines. Once the attackers gain access, they can use a virtual machine as a launch point for compromising other machines on the Azure Virtual Network. The attackers could also access and attack networked devices outside of Azure. We recommend you disable SSH access over the internet to Network Security Groups.

## Response

Resource: azurerm_network_security_rule Arguments: access + protocol + destination_port_range + source_address_prefix resource "azurerm_network_security_rule" "example" { - access = "Allow" - protocol = "TCP" - destination_port_range = ["22" / <port range including 22>]] - source_address_prefix = "*" / "0.0.0.0" / "<nw>/0" / "/0" / "internet" / "any" }
