# Azure Virtual machine NIC has IP forwarding enabled misconfiguration detected in code
RuleID: APPSEC_AZURE_118
Sev: LOW
Cat: Public Exposure
Subcat: VPC VCN VNet
FW: Terraform, Terraform Plan
Prov: AZURE
MappedRule: 544264bb-eb95-4142-90b3-f7f41d5ef311
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-118

## Impact

By disabling IP forwarding on the NIC of your Azure virtual machine, you can help to prevent the virtual machine from acting as a router and forwarding traffic to unintended destinations. This can help to improve the security of your virtual machine and protect it from potential threats such as man-in-the-middle attacks or data breaches.

## How to Fix

Resource: azurerm_network_interface Arguments: enable_ip_forwarding resource "azurerm_network_interface" "example" { ... + enable_ip_forwarding = false }
