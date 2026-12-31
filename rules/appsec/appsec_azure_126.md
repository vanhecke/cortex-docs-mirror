# Azure Service Fabric cluster not configured with cluster protection level security misconfiguration
RuleID: APPSEC_AZURE_126
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform, Terraform Plan
Prov: AZURE
MappedRule: 0829d935-1c76-4f15-99f3-79addd6b7742
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-azure-126

## Impact

Service Fabric provides three levels of protection (None, Sign and EncryptAndSign) for node-to-node communication using a primary cluster certificate. Set the protection level to ensure that all node-to-node messages are encrypted and digitally signed

## How to Fix

Resource: azurerm_service_fabric_cluster Arguments: fabric_settings resource "azurerm_service_fabric_cluster" "example" { ... + azure_active_directory { + tenant_id = "tenant" } ... }
