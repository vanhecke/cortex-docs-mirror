# API management services do not use virtual networks misconfiguration detected in code
RuleID: APPSEC_AZURE_107
Sev: LOW
Cat: Public Exposure
Subcat: APIs
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-azure-107

## Impact

A virtual network is a logical network in Azure that is isolated from other networks. When you configure your API management service to use a virtual network, you can control the inbound and outbound network traffic to and from your service using network security groups (NSGs) and service endpoints. This can help to improve the security of your service and protect it from unauthorized access or attacks.

## How to Fix

Resource: azurerm_api_management Arguments: virtual_network_configuration resource "azurerm_api_management" "example" { ... + virtual_network_configuration { subnet_id = azure_subnet.subnet_not_public_ip.id } .... }
